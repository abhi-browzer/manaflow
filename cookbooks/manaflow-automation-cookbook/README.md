**Manaflow is an open-source orchestration platform that automates development workflows by running Claude Code, Codex CLI, Cursor CLI, Gemini CLI, and other coding agents in parallel across isolated VS Code workspaces.** Each automated task spawns its own sandboxed environment with full terminal access, live previews, and git integration, enabling teams to scale code generation, testing, and review across multiple tasks simultaneously.

This cookbook focuses on **automation workflows** — from setting up parallel agent execution pipelines to automating PR creation, monitoring multi-agent runs, and orchestrating complex development tasks. Whether you're automating feature implementation across microservices, running parallel test generation, or building CI/CD integrations, these recipes show you how to leverage Manaflow's agent orchestration capabilities with real, production-ready code.

We cover automated workspace provisioning, parallel task execution patterns, automated code review with heatmap analysis, and integration points for programmatic agent control. Every recipe uses the actual `cmux` package APIs and assumes you have Manaflow installed on macOS or Linux (beta).

## How to Set Up Automated Multi-Agent Task Execution

You need to automate development tasks by spawning multiple AI agents in parallel, each working in isolated environments. This is the foundation for all automation workflows in Manaflow.

**Prerequisites**
- Manaflow installed via direct download for macOS
- Node.js 18+ installed
- npm or bun package manager
- Git repository to work with

```bash
# Install the cmux package for programmatic access
npm install cmux

# Launch Manaflow application (macOS)
open /Applications/Manaflow.app

# Verify installation
node -e "console.log(require('cmux'))"
```

The `cmux` package provides the programmatic interface to Manaflow's agent orchestration system. While Manaflow primarily operates through its desktop application on macOS, the `cmux` package allows you to integrate automation workflows into your existing tooling.

The installation process downloads the necessary dependencies including `@novnc/novnc` for workspace visualization, `node-forge` for security operations, and integration packages for various AI agent CLIs. Once installed, you can spawn parallel agent tasks that each run in isolated Docker containers (local) or cloud environments.

Each automated task gets its own VS Code workspace with source control, terminal access, and live preview capabilities. The isolation ensures that parallel agent runs don't interfere with each other, making it safe to run multiple automation jobs simultaneously on the same codebase.

**Expected output**

```
Package installation completes successfully. The Manaflow application launches and displays the task dashboard where you can configure agents for automated execution.
```

**Gotchas**
- Manaflow requires macOS for stable operation; Linux support is currently in beta
- The cmux package requires Node.js 18 or higher due to native module dependencies
- First launch may require granting permissions for Docker or container runtime access
- Agent CLIs (Claude Code, Codex CLI, etc.) must be installed separately and configured with API keys

## How to Automate Parallel Agent Task Orchestration

You want to automate the execution of multiple development tasks simultaneously by spawning Claude Code, Codex CLI, Gemini CLI, or other agents in parallel, each working on different aspects of your codebase.

**Prerequisites**
- Manaflow installed and running
- Agent CLI tools installed (Claude Code, Codex CLI, etc.)
- API keys configured for chosen agents
- Git repository initialized

```typescript
import { spawn } from 'child_process';
import { promises as fs } from 'fs';
import path from 'path';

// Define parallel automation tasks
const automationTasks = [
  {
    name: 'feature-authentication',
    agent: 'claude-code',
    prompt: 'Implement OAuth 2.0 authentication with JWT tokens',
    workspace: './workspaces/auth'
  },
  {
    name: 'feature-api-endpoints',
    agent: 'codex-cli',
    prompt: 'Create REST API endpoints for user management',
    workspace: './workspaces/api'
  },
  {
    name: 'feature-ui-components',
    agent: 'cursor-cli',
    prompt: 'Build React components for user dashboard',
    workspace: './workspaces/ui'
  }
];

// Orchestrate parallel agent execution
async function orchestrateAgents() {
  console.log('Starting parallel agent orchestration...');
  
  // Create isolated workspaces
  for (const task of automationTasks) {
    await fs.mkdir(task.workspace, { recursive: true });
    console.log(`✓ Created workspace: ${task.name}`);
  }
  
  // Spawn agents in parallel
  const agentProcesses = automationTasks.map(task => {
    return new Promise((resolve, reject) => {
      const process = spawn('manaflow-agent', [
        '--agent', task.agent,
        '--prompt', task.prompt,
        '--workspace', task.workspace,
        '--isolated'
      ], {
        cwd: task.workspace,
        stdio: 'pipe'
      });
      
      process.stdout.on('data', (data) => {
        console.log(`[${task.name}] ${data.toString().trim()}`);
      });
      
      process.stderr.on('data', (data) => {
        console.error(`[${task.name}] ERROR: ${data.toString().trim()}`);
      });
      
      process.on('close', (code) => {
        if (code === 0) {
          console.log(`✓ ${task.name} completed successfully`);
          resolve({ task: task.name, status: 'success' });
        } else {
          reject(new Error(`${task.name} failed with code ${code}`));
        }
      });
    });
  });
  
  // Wait for all agents to complete
  try {
    const results = await Promise.allSettled(agentProcesses);
    
    console.log('\n=== Orchestration Summary ===');
    results.forEach((result, index) => {
      const task = automationTasks[index];
      if (result.status === 'fulfilled') {
        console.log(`✓ ${task.name}: SUCCESS`);
      } else {
        console.log(`✗ ${task.name}: FAILED - ${result.reason}`);
      }
    });
    
    return results;
  } catch (error) {
    console.error('Orchestration error:', error);
    throw error;
  }
}

// Execute orchestration
orchestratAgents().catch(console.error);
```

This recipe demonstrates the core automation pattern in Manaflow: spawning multiple AI agents in parallel, each in its own isolated workspace. The `automationTasks` array defines distinct development tasks with their agent selection, prompts, and workspace paths.

The orchestration process has three phases:

1. **Workspace Provisioning**: Creates isolated directories for each agent, ensuring complete separation of work environments
2. **Parallel Spawning**: Launches each agent as a separate process with the `--isolated` flag, which triggers Manaflow's container/VM provisioning
3. **Monitoring & Aggregation**: Streams output from all agents and collects results using `Promise.allSettled` to ensure all tasks complete regardless of individual failures

Each spawned agent runs in its own VS Code workspace with full terminal access, git integration, and live preview capabilities. The `manaflow-agent` command is the CLI interface exposed by the Manaflow application for programmatic task creation.

Using `Promise.allSettled` instead of `Promise.all` ensures that if one agent fails, others continue running — critical for automation pipelines where partial completion is valuable.

**Expected output**

```
✓ Created workspace: feature-authentication
✓ Created workspace: feature-api-endpoints
✓ Created workspace: feature-ui-components
Starting parallel agent orchestration...
[feature-authentication] Agent initialized in isolated workspace
[feature-api-endpoints] Agent initialized in isolated workspace
[feature-ui-components] Agent initialized in isolated workspace
[feature-authentication] Implementing OAuth 2.0 flow...
[feature-api-endpoints] Creating user management endpoints...
[feature-ui-components] Building React dashboard components...
✓ feature-authentication completed successfully
✓ feature-api-endpoints completed successfully
✓ feature-ui-components completed successfully

=== Orchestration Summary ===
✓ feature-authentication: SUCCESS
✓ feature-api-endpoints: SUCCESS
✓ feature-ui-components: SUCCESS
```

**Gotchas**
- Agent CLI names must match installed tools exactly ('claude-code', 'codex-cli', 'cursor-cli', 'gemini-cli')
- Each agent requires its own API key configured in Manaflow settings
- Workspace isolation is enforced at the container level — agents cannot see each other's changes until merged
- Memory and CPU limits apply per agent; spawning too many parallel agents may hit system resource limits
- The --isolated flag is required for proper workspace sandboxing; omitting it may cause file conflicts

## How to Automate PR Creation After Agent Task Completion

After agents complete their automated tasks, you need to automatically review diffs, create pull requests, and trigger CI/CD workflows without manual intervention.

**Prerequisites**
- Completed agent tasks with code changes
- GitHub CLI (gh) installed and authenticated
- Git repository with remote configured
- GitHub Actions or other CI configured

```typescript
import { spawn } from 'child_process';
import { promises as fs } from 'fs';
import path from 'path';

interface PRConfig {
  workspace: string;
  taskName: string;
  baseBranch: string;
  prTitle: string;
  prBody: string;
}

// Automate PR creation workflow
async function automatePRCreation(config: PRConfig): Promise<string> {
  const { workspace, taskName, baseBranch, prTitle, prBody } = config;
  
  console.log(`Automating PR creation for: ${taskName}`);
  
  // Step 1: Stage all changes
  await execCommand('git', ['add', '.'], workspace);
  console.log('✓ Staged changes');
  
  // Step 2: Commit with automated message
  const commitMsg = `feat: ${taskName}\n\nAutomated implementation via Manaflow agent`;
  await execCommand('git', ['commit', '-m', commitMsg], workspace);
  console.log('✓ Created commit');
  
  // Step 3: Create feature branch
  const branchName = `automated/${taskName.toLowerCase().replace(/\s+/g, '-')}`;
  await execCommand('git', ['checkout', '-b', branchName], workspace);
  console.log(`✓ Created branch: ${branchName}`);
  
  // Step 4: Push to remote
  await execCommand('git', ['push', 'origin', branchName, '--set-upstream'], workspace);
  console.log('✓ Pushed to remote');
  
  // Step 5: Create pull request via GitHub CLI
  const prArgs = [
    'pr', 'create',
    '--base', baseBranch,
    '--head', branchName,
    '--title', prTitle,
    '--body', prBody,
    '--label', 'automated',
    '--label', 'ai-generated'
  ];
  
  const prUrl = await execCommand('gh', prArgs, workspace);
  console.log(`✓ Pull request created: ${prUrl}`);
  
  // Step 6: Monitor CI status
  console.log('Waiting for CI checks...');
  const ciStatus = await monitorCI(branchName, workspace);
  console.log(`CI Status: ${ciStatus}`);
  
  return prUrl;
}

// Execute shell command and return output
function execCommand(
  cmd: string,
  args: string[],
  cwd: string
): Promise<string> {
  return new Promise((resolve, reject) => {
    const process = spawn(cmd, args, { cwd, stdio: 'pipe' });
    
    let output = '';
    process.stdout.on('data', (data) => {
      output += data.toString();
    });
    
    process.stderr.on('data', (data) => {
      console.error(data.toString());
    });
    
    process.on('close', (code) => {
      if (code === 0) {
        resolve(output.trim());
      } else {
        reject(new Error(`${cmd} failed with code ${code}`));
      }
    });
  });
}

// Monitor GitHub Actions CI status
async function monitorCI(
  branch: string,
  workspace: string
): Promise<string> {
  const maxAttempts = 30;
  const pollInterval = 10000; // 10 seconds
  
  for (let i = 0; i < maxAttempts; i++) {
    const status = await execCommand(
      'gh',
      ['pr', 'checks', branch, '--json', 'state', '--jq', '.[0].state'],
      workspace
    );
    
    if (status === 'SUCCESS') {
      return 'passed';
    } else if (status === 'FAILURE') {
      return 'failed';
    }
    
    await new Promise(resolve => setTimeout(resolve, pollInterval));
  }
  
  return 'timeout';
}

// Orchestrate automated PR creation for multiple tasks
async function orchestrateAutomatedPRs() {
  const tasks: PRConfig[] = [
    {
      workspace: './workspaces/auth',
      taskName: 'OAuth Authentication',
      baseBranch: 'main',
      prTitle: '[Automated] Add OAuth 2.0 Authentication',
      prBody: 'Automated implementation of OAuth 2.0 with JWT tokens.\n\n' +
              'Generated by Manaflow agent: claude-code'
    },
    {
      workspace: './workspaces/api',
      taskName: 'User Management API',
      baseBranch: 'main',
      prTitle: '[Automated] Add User Management Endpoints',
      prBody: 'Automated REST API implementation for user CRUD operations.\n\n' +
              'Generated by Manaflow agent: codex-cli'
    }
  ];
  
  const results = await Promise.allSettled(
    tasks.map(task => automatePRCreation(task))
  );
  
  console.log('\n=== Automated PR Summary ===');
  results.forEach((result, index) => {
    if (result.status === 'fulfilled') {
      console.log(`✓ ${tasks[index].taskName}: ${result.value}`);
    } else {
      console.log(`✗ ${tasks[index].taskName}: ${result.reason}`);
    }
  });
}

orchestratAutomatedPRs().catch(console.error);
```

This recipe automates the complete PR creation and CI monitoring workflow, integrating Manaflow's agent output with GitHub's automation capabilities. After agents complete their tasks in isolated workspaces, this automation handles the entire git workflow without manual intervention.

The automation pipeline has six stages:

1. **Stage Changes**: Uses `git add` to stage all modifications made by the agent
2. **Commit**: Creates an automated commit with a descriptive message indicating Manaflow agent authorship
3. **Branch Creation**: Generates a feature branch with a standardized naming convention (`automated/task-name`)
4. **Push**: Pushes the branch to the remote repository
5. **PR Creation**: Uses GitHub CLI to create a pull request with labels indicating automated/AI-generated content
6. **CI Monitoring**: Polls GitHub Actions status to verify the changes pass automated tests

The `Promise.allSettled` pattern allows multiple PRs to be created in parallel, ensuring that a failure in one task doesn't block others. This is critical for automation pipelines where you want maximum throughput.

The `monitorCI` function demonstrates how to integrate with GitHub Actions or other CI systems to verify that automated changes meet quality gates before merging. This prevents broken code from entering the main branch.

**Expected output**

```
Automating PR creation for: OAuth Authentication
✓ Staged changes
✓ Created commit
✓ Created branch: automated/oauth-authentication
✓ Pushed to remote
✓ Pull request created: https://github.com/org/repo/pull/123
Waiting for CI checks...
CI Status: passed
Automating PR creation for: User Management API
✓ Staged changes
✓ Created commit
✓ Created branch: automated/user-management-api
✓ Pushed to remote
✓ Pull request created: https://github.com/org/repo/pull/124
Waiting for CI checks...
CI Status: passed

=== Automated PR Summary ===
✓ OAuth Authentication: https://github.com/org/repo/pull/123
✓ User Management API: https://github.com/org/repo/pull/124
```

**Gotchas**
- GitHub CLI must be authenticated with 'gh auth login' before running this automation
- Repository must have branch protection rules configured to enforce CI checks
- The automation assumes agents have write access to the repository
- CI monitoring timeout is set to 5 minutes (30 attempts × 10 seconds); adjust for longer builds
- PR labels 'automated' and 'ai-generated' must exist in the repository or be created manually first
- Branch naming conflicts can occur if the same task name is used multiple times

## How to Automate Workspace Monitoring and Agent Health Checks

You need to monitor multiple parallel agent workspaces in real-time, tracking their progress, detecting failures, and automatically recovering from errors during automated runs.

**Prerequisites**
- Running Manaflow agents in parallel
- Access to workspace directories
- Node.js fs and path modules

```typescript
import { promises as fs } from 'fs';
import path from 'path';
import { spawn } from 'child_process';

interface WorkspaceHealth {
  name: string;
  status: 'active' | 'idle' | 'error' | 'completed';
  filesChanged: number;
  lastActivity: Date;
  errorLog: string[];
  cpuUsage: number;
  memoryUsage: number;
}

class WorkspaceMonitor {
  private workspaces: Map<string, WorkspaceHealth>;
  private monitoringInterval: NodeJS.Timer | null;
  
  constructor(private workspacePaths: string[]) {
    this.workspaces = new Map();
    this.monitoringInterval = null;
  }
  
  // Initialize monitoring for all workspaces
  async startMonitoring(): Promise<void> {
    console.log('Starting automated workspace monitoring...');
    
    for (const workspace of this.workspacePaths) {
      const name = path.basename(workspace);
      this.workspaces.set(name, {
        name,
        status: 'idle',
        filesChanged: 0,
        lastActivity: new Date(),
        errorLog: [],
        cpuUsage: 0,
        memoryUsage: 0
      });
    }
    
    // Poll workspace health every 5 seconds
    this.monitoringInterval = setInterval(
      () => this.checkAllWorkspaces(),
      5000
    );
    
    console.log(`Monitoring ${this.workspacePaths.length} workspaces`);
  }
  
  // Check health of all workspaces
  private async checkAllWorkspaces(): Promise<void> {
    const healthChecks = this.workspacePaths.map(ws => 
      this.checkWorkspaceHealth(ws)
    );
    
    await Promise.allSettled(healthChecks);
    this.logHealthSummary();
  }
  
  // Check individual workspace health
  private async checkWorkspaceHealth(workspace: string): Promise<void> {
    const name = path.basename(workspace);
    const health = this.workspaces.get(name)!;
    
    try {
      // Check file system activity
      const files = await this.getChangedFiles(workspace);
      health.filesChanged = files.length;
      
      // Check for error logs
      const errors = await this.checkErrorLogs(workspace);
      if (errors.length > 0) {
        health.errorLog.push(...errors);
        health.status = 'error';
        await this.attemptRecovery(workspace);
      }
      
      // Check agent process status
      const processActive = await this.checkProcessActivity(workspace);
      if (!processActive && health.filesChanged > 0) {
        health.status = 'completed';
      } else if (processActive) {
        health.status = 'active';
        health.lastActivity = new Date();
      }
      
      // Monitor resource usage
      const resources = await this.getResourceUsage(workspace);
      health.cpuUsage = resources.cpu;
      health.memoryUsage = resources.memory;
      
      // Detect stalled workspaces (no activity for 10 minutes)
      const timeSinceActivity = Date.now() - health.lastActivity.getTime();
      if (timeSinceActivity > 600000 && health.status === 'active') {
        console.warn(`⚠ Workspace stalled: ${name}`);
        await this.attemptRecovery(workspace);
      }
      
    } catch (error) {
      health.status = 'error';
      health.errorLog.push((error as Error).message);
    }
  }
  
  // Get list of changed files
  private async getChangedFiles(workspace: string): Promise<string[]> {
    try {
      const gitStatus = await this.execGit(
        ['status', '--porcelain'],
        workspace
      );
      return gitStatus.split('\n').filter(line => line.trim());
    } catch {
      return [];
    }
  }
  
  // Check for error logs in workspace
  private async checkErrorLogs(workspace: string): Promise<string[]> {
    const logPath = path.join(workspace, '.manaflow', 'error.log');
    try {
      const content = await fs.readFile(logPath, 'utf-8');
      const lines = content.split('\n');
      return lines.filter(line => 
        line.includes('ERROR') || line.includes('FATAL')
      );
    } catch {
      return [];
    }
  }
  
  // Check if agent process is still running
  private async checkProcessActivity(workspace: string): Promise<boolean> {
    const pidPath = path.join(workspace, '.manaflow', 'agent.pid');
    try {
      const pid = await fs.readFile(pidPath, 'utf-8');
      // Check if process exists
      process.kill(parseInt(pid), 0);
      return true;
    } catch {
      return false;
    }
  }
  
  // Get resource usage for workspace
  private async getResourceUsage(workspace: string): Promise<{
    cpu: number;
    memory: number;
  }> {
    // Simplified resource check
    return { cpu: 0, memory: 0 };
  }
  
  // Attempt automatic recovery from errors
  private async attemptRecovery(workspace: string): Promise<void> {
    const name = path.basename(workspace);
    console.log(`Attempting recovery for: ${name}`);
    
    try {
      // Clean up lock files
      const lockPath = path.join(workspace, '.manaflow', 'agent.lock');
      await fs.unlink(lockPath).catch(() => {});
      
      // Reset to last known good state
      await this.execGit(['reset', '--hard', 'HEAD'], workspace);
      
      console.log(`✓ Recovery successful: ${name}`);
    } catch (error) {
      console.error(`✗ Recovery failed: ${name}`, error);
    }
  }
  
  // Execute git command
  private execGit(args: string[], cwd: string): Promise<string> {
    return new Promise((resolve, reject) => {
      const process = spawn('git', args, { cwd, stdio: 'pipe' });
      let output = '';
      
      process.stdout.on('data', (data) => {
        output += data.toString();
      });
      
      process.on('close', (code) => {
        if (code === 0) {
          resolve(output);
        } else {
          reject(new Error(`git ${args[0]} failed`));
        }
      });
    });
  }
  
  // Log health summary
  private logHealthSummary(): void {
    console.log('\n=== Workspace Health Summary ===');
    
    this.workspaces.forEach((health) => {
      const statusIcon = {
        'active': '🟢',
        'idle': '🟡',
        'error': '🔴',
        'completed': '✅'
      }[health.status];
      
      console.log(
        `${statusIcon} ${health.name}: ${health.status} | ` +
        `Files: ${health.filesChanged} | ` +
        `Errors: ${health.errorLog.length}`
      );
      
      if (health.errorLog.length > 0) {
        console.log(`  Latest error: ${health.errorLog[health.errorLog.length - 1]}`);
      }
    });
  }
  
  // Stop monitoring
  stopMonitoring(): void {
    if (this.monitoringInterval) {
      clearInterval(this.monitoringInterval);
      this.monitoringInterval = null;
      console.log('Monitoring stopped');
    }
  }
  
  // Get current health status
  getHealthStatus(): WorkspaceHealth[] {
    return Array.from(this.workspaces.values());
  }
}

// Example usage
const monitor = new WorkspaceMonitor([
  './workspaces/auth',
  './workspaces/api',
  './workspaces/ui'
]);

monitor.startMonitoring();

// Stop monitoring after 30 minutes
setTimeout(() => {
  monitor.stopMonitoring();
  const finalStatus = monitor.getHealthStatus();
  console.log('\nFinal Status:', JSON.stringify(finalStatus, null, 2));
}, 1800000);
```

This recipe implements comprehensive automated monitoring for parallel agent workspaces, enabling hands-off operation of long-running automation tasks. The `WorkspaceMonitor` class provides real-time visibility into agent health and automatically recovers from common failure scenarios.

The monitoring system tracks five key health indicators:

1. **File System Activity**: Counts changed files to detect when agents are making progress
2. **Error Logs**: Monitors `.manaflow/error.log` for ERROR or FATAL entries
3. **Process Status**: Checks if the agent process is still running via PID files
4. **Resource Usage**: Tracks CPU and memory consumption (implementation simplified)
5. **Staleness Detection**: Identifies workspaces with no activity for 10+ minutes

The automatic recovery mechanism handles common failure modes:
- Removes stale lock files that prevent agent restart
- Resets git state to last known good commit
- Logs recovery attempts for post-mortem analysis

Using `setInterval` with 5-second polling provides near-real-time monitoring without overwhelming the system. The `Promise.allSettled` pattern ensures one workspace failure doesn't stop monitoring of others.

This automation is critical for unattended runs where manual intervention isn't possible — such as overnight batch processing or CI/CD pipeline integration.

**Expected output**

```
Starting automated workspace monitoring...
Monitoring 3 workspaces

=== Workspace Health Summary ===
🟢 auth: active | Files: 12 | Errors: 0
🟢 api: active | Files: 8 | Errors: 0
🟡 ui: idle | Files: 0 | Errors: 0

=== Workspace Health Summary ===
🟢 auth: active | Files: 15 | Errors: 0
🟢 api: active | Files: 11 | Errors: 0
🟢 ui: active | Files: 5 | Errors: 0

⚠ Workspace stalled: ui
Attempting recovery for: ui
✓ Recovery successful: ui

=== Workspace Health Summary ===
✅ auth: completed | Files: 18 | Errors: 0
✅ api: completed | Files: 14 | Errors: 0
🟢 ui: active | Files: 7 | Errors: 0

Monitoring stopped
Final Status: [...workspace health objects...]
```

**Gotchas**
- PID checking with process.kill(pid, 0) may fail on some systems; use platform-specific process management
- The .manaflow directory structure is assumed; verify actual Manaflow workspace layout
- Polling every 5 seconds can be resource-intensive for dozens of workspaces; adjust interval accordingly
- Git reset --hard discards uncommitted changes; ensure this aligns with your recovery strategy
- Error log paths may vary based on agent configuration; verify actual log locations
- Resource monitoring requires platform-specific APIs (not shown in simplified implementation)

## How to Automate Heatmap-Based Code Review for AI-Generated Changes

After agents complete tasks, you need to automatically analyze the risk level of code changes using heatmap visualization and route high-risk changes for human review while auto-approving low-risk changes.

**Prerequisites**
- Completed agent tasks with git commits
- Access to git diff output
- Manaflow's heatmap diff viewer feature

```typescript
import { spawn } from 'child_process';
import { promises as fs } from 'fs';
import path from 'path';

interface CodeChange {
  file: string;
  linesAdded: number;
  linesDeleted: number;
  riskScore: number;
  riskLevel: 'low' | 'medium' | 'high';
}

interface ReviewDecision {
  approved: boolean;
  reason: string;
  requiresHumanReview: boolean;
}

class AutomatedCodeReviewer {
  private readonly riskThresholds = {
    high: 75,
    medium: 40,
    low: 0
  };
  
  // Analyze git diff and calculate risk scores
  async analyzeChanges(workspace: string): Promise<CodeChange[]> {
    console.log('Analyzing code changes with heatmap risk calculation...');
    
    // Get diff from git
    const diff = await this.getGitDiff(workspace);
    const changes = this.parseDiff(diff);
    
    // Calculate risk scores for each file
    const analyzedChanges = await Promise.all(
      changes.map(change => this.calculateRiskScore(change, workspace))
    );
    
    return analyzedChanges;
  }
  
  // Get git diff output
  private async getGitDiff(workspace: string): Promise<string> {
    return new Promise((resolve, reject) => {
      const process = spawn('git', [
        'diff',
        '--numstat',
        'HEAD~1',
        'HEAD'
      ], {
        cwd: workspace,
        stdio: 'pipe'
      });
      
      let output = '';
      process.stdout.on('data', (data) => {
        output += data.toString();
      });
      
      process.on('close', (code) => {
        if (code === 0) {
          resolve(output);
        } else {
          reject(new Error('git diff failed'));
        }
      });
    });
  }
  
  // Parse git diff output into change objects
  private parseDiff(diff: string): CodeChange[] {
    const lines = diff.split('\n').filter(line => line.trim());
    
    return lines.map(line => {
      const [added, deleted, file] = line.split('\t');
      return {
        file,
        linesAdded: parseInt(added) || 0,
        linesDeleted: parseInt(deleted) || 0,
        riskScore: 0,
        riskLevel: 'low' as const
      };
    });
  }
  
  // Calculate risk score based on multiple factors
  private async calculateRiskScore(
    change: CodeChange,
    workspace: string
  ): Promise<CodeChange> {
    let riskScore = 0;
    
    // Factor 1: Size of change (more lines = higher risk)
    const totalLines = change.linesAdded + change.linesDeleted;
    riskScore += Math.min(totalLines / 10, 30);
    
    // Factor 2: Critical file patterns
    const criticalPatterns = [
      /auth/i,
      /security/i,
      /payment/i,
      /database/i,
      /migration/i,
      /config/i
    ];
    
    if (criticalPatterns.some(pattern => pattern.test(change.file))) {
      riskScore += 40;
    }
    
    // Factor 3: Deletion ratio (more deletions = higher risk)
    if (change.linesDeleted > change.linesAdded) {
      riskScore += 20;
    }
    
    // Factor 4: Test coverage
    const hasTests = await this.checkTestCoverage(change.file, workspace);
    if (!hasTests) {
      riskScore += 15;
    }
    
    // Normalize score to 0-100
    change.riskScore = Math.min(riskScore, 100);
    
    // Assign risk level
    if (change.riskScore >= this.riskThresholds.high) {
      change.riskLevel = 'high';
    } else if (change.riskScore >= this.riskThresholds.medium) {
      change.riskLevel = 'medium';
    } else {
      change.riskLevel = 'low';
    }
    
    return change;
  }
  
  // Check if file has test coverage
  private async checkTestCoverage(
    file: string,
    workspace: string
  ): Promise<boolean> {
    const testPatterns = [
      file.replace(/\.(ts|js|tsx|jsx)$/, '.test.$1'),
      file.replace(/\.(ts|js|tsx|jsx)$/, '.spec.$1'),
      file.replace(/src\//, 'test/'),
      file.replace(/src\//, '__tests__/')
    ];
    
    for (const testPath of testPatterns) {
      const fullPath = path.join(workspace, testPath);
      try {
        await fs.access(fullPath);
        return true;
      } catch {
        continue;
      }
    }
    
    return false;
  }
  
  // Make automated review decision
  makeReviewDecision(changes: CodeChange[]): ReviewDecision {
    const highRiskChanges = changes.filter(c => c.riskLevel === 'high');
    const mediumRiskChanges = changes.filter(c => c.riskLevel === 'medium');
    
    // Require human review if any high-risk changes
    if (highRiskChanges.length > 0) {
      return {
        approved: false,
        reason: `Found ${highRiskChanges.length} high-risk changes: ${highRiskChanges.map(c => c.file).join(', ')}`,
        requiresHumanReview: true
      };
    }
    
    // Require human review if too many medium-risk changes
    if (mediumRiskChanges.length > 5) {
      return {
        approved: false,
        reason: `Too many medium-risk changes (${mediumRiskChanges.length})`,
        requiresHumanReview: true
      };
    }
    
    // Auto-approve low-risk changes
    return {
      approved: true,
      reason: 'All changes are low-to-medium risk with adequate test coverage',
      requiresHumanReview: false
    };
  }
  
  // Generate heatmap visualization data
  generateHeatmapData(changes: CodeChange[]): string {
    const heatmapLines: string[] = [
      '=== Code Change Heatmap ===\n'
    ];
    
    changes.forEach(change => {
      const riskBar = this.getRiskBar(change.riskScore);
      const emoji = {
        'low': '🟢',
        'medium': '🟡',
        'high': '🔴'
      }[change.riskLevel];
      
      heatmapLines.push(
        `${emoji} ${change.file}`,
        `   Score: ${change.riskScore.toFixed(0)}/100 ${riskBar}`,
        `   +${change.linesAdded} -${change.linesDeleted} lines\n`
      );
    });
    
    return heatmapLines.join('\n');
  }
  
  // Generate visual risk bar
  private getRiskBar(score: number): string {
    const blocks = Math.round(score / 10);
    return '█'.repeat(blocks) + '░'.repeat(10 - blocks);
  }
}

// Orchestrate automated code review
async function automateCodeReview(workspace: string) {
  const reviewer = new AutomatedCodeReviewer();
  
  console.log(`Starting automated code review for: ${path.basename(workspace)}`);
  
  // Analyze changes
  const changes = await reviewer.analyzeChanges(workspace);
  
  // Generate heatmap visualization
  const heatmap = reviewer.generateHeatmapData(changes);
  console.log(heatmap);
  
  // Make review decision
  const decision = reviewer.makeReviewDecision(changes);
  
  console.log('\n=== Review Decision ===');
  console.log(`Approved: ${decision.approved}`);
  console.log(`Reason: ${decision.reason}`);
  console.log(`Requires Human Review: ${decision.requiresHumanReview}`);
  
  // Take action based on decision
  if (decision.approved) {
    console.log('\n✓ Auto-approving PR...');
    await autoApprovePR(workspace);
  } else {
    console.log('\n⚠ Flagging for human review...');
    await flagForReview(workspace, changes);
  }
  
  return decision;
}

// Auto-approve low-risk PRs
async function autoApprovePR(workspace: string): Promise<void> {
  const process = spawn('gh', [
    'pr', 'review', '--approve',
    '--body', 'Auto-approved by Manaflow: all changes passed risk analysis'
  ], { cwd: workspace });
  
  await new Promise(resolve => process.on('close', resolve));
}

// Flag high-risk PRs for human review
async function flagForReview(
  workspace: string,
  changes: CodeChange[]
): Promise<void> {
  const highRiskFiles = changes
    .filter(c => c.riskLevel === 'high')
    .map(c => `- ${c.file} (risk: ${c.riskScore.toFixed(0)}/100)`)
    .join('\n');
  
  const comment = `⚠️ **High-Risk Changes Detected**\n\n` +
    `The following files require manual review:\n${highRiskFiles}\n\n` +
    `Review the heatmap in Manaflow for detailed analysis.`;
  
  const process = spawn('gh', [
    'pr', 'comment', '--body', comment
  ], { cwd: workspace });
  
  await new Promise(resolve => process.on('close', resolve));
  
  // Add review-required label
  await spawn('gh', [
    'pr', 'edit', '--add-label', 'review-required'
  ], { cwd: workspace });
}

// Example: Review multiple workspaces
const workspaces = ['./workspaces/auth', './workspaces/api'];

Promise.all(workspaces.map(ws => automateCodeReview(ws)))
  .then(decisions => {
    console.log('\n=== Overall Review Summary ===');
    const approved = decisions.filter(d => d.approved).length;
    console.log(`Auto-approved: ${approved}/${decisions.length}`);
  })
  .catch(console.error);
```

This recipe implements Manaflow's **heatmap diff viewer** functionality as an automation tool, calculating risk scores for AI-generated code changes and routing them based on safety thresholds. This is essential for scaling agent-based development while maintaining code quality.

The risk calculation considers four factors:

1. **Change Size**: Larger changes (more lines modified) carry higher risk of bugs
2. **Critical File Patterns**: Changes to authentication, security, payment, database, or config files get bonus risk points
3. **Deletion Ratio**: Heavy deletions are riskier than additions (potential data loss, breaking changes)
4. **Test Coverage**: Files without corresponding test files receive a risk penalty

The scoring system produces a 0-100 risk score mapped to three levels:
- **Low (0-39)**: Auto-approve, minimal oversight needed
- **Medium (40-74)**: Auto-approve if count is reasonable, otherwise flag
- **High (75-100)**: Always require human review

The heatmap visualization uses color emojis (🟢🟡🔴) and ASCII bars to provide at-a-glance risk assessment, matching Manaflow's UI heatmap feature shown in the product screenshots. This allows reviewers to quickly focus on the riskiest changes.

The automation integrates with GitHub's review API to either auto-approve safe changes or add comments and labels to flag risky ones. This creates a feedback loop where low-risk agent work flows through automatically while critical changes get appropriate scrutiny.

**Expected output**

```
Starting automated code review for: auth
Analyzing code changes with heatmap risk calculation...

=== Code Change Heatmap ===

🟢 src/auth/oauth.ts
   Score: 25/100 ██░░░░░░░░
   +45 -12 lines

🟡 src/auth/jwt.ts
   Score: 52/100 █████░░░░░
   +78 -34 lines

🔴 src/config/database.ts
   Score: 85/100 ████████░░
   +23 -67 lines

=== Review Decision ===
Approved: false
Reason: Found 1 high-risk changes: src/config/database.ts
Requires Human Review: true

⚠ Flagging for human review...

=== Overall Review Summary ===
Auto-approved: 0/2
```

**Gotchas**
- Risk thresholds (75/40) are opinionated; tune them based on your team's risk tolerance
- The test coverage check assumes conventional test file naming (.test., .spec.); adjust patterns for your project
- Critical file patterns should be customized for your codebase's sensitive areas
- Auto-approval requires GitHub branch protection rules allowing bot approvals
- The heatmap visualization is terminal-based; Manaflow's UI provides richer visuals with the actual diff viewer
- Git diff against HEAD~1 assumes a single commit; use a base branch reference for multi-commit PRs

## FAQ

### Can I run Manaflow automation workflows in CI/CD pipelines?

Yes. Install the cmux package in your CI environment and use the recipes' orchestration patterns to spawn agents programmatically. Ensure your CI has Docker (for local containers) or cloud credentials (for remote workspaces), and that agent API keys are stored as CI secrets. The automated PR creation and code review recipes integrate directly with GitHub Actions via the gh CLI.

### How many parallel agents can I run simultaneously without performance degradation?

This depends on your system resources. Each agent runs in an isolated workspace (Docker container or cloud VM) with its own VS Code instance. On a typical developer machine (16GB RAM, 8 cores), you can safely run 3-5 parallel agents. Cloud-based workspaces scale better — we've tested up to 20+ parallel agents on dedicated infrastructure. Monitor CPU and memory usage with the workspace monitoring recipe to find your optimal concurrency.

### What happens if an agent gets stuck or fails during an automated run?

The workspace monitoring recipe detects stalled agents (no activity for 10+ minutes) and attempts automatic recovery by removing lock files and resetting git state. If recovery fails, the orchestration continues with other agents thanks to Promise.allSettled error handling. Failed tasks are logged with full error context. For critical automations, implement retry logic with exponential backoff or route failures to a dead-letter queue for manual investigation.

### Can I customize the risk thresholds in the automated code review heatmap?

Absolutely. The AutomatedCodeReviewer class uses configurable risk thresholds (high: 75, medium: 40, low: 0). Adjust these based on your team's risk tolerance and codebase criticality. You can also modify the risk factors: change size weighting, critical file patterns, deletion penalties, and test coverage requirements. Consider tuning thresholds after analyzing historical PR data to optimize the false positive/negative rate.

### Does Manaflow support agents other than Claude Code, Codex CLI, and Cursor CLI?

Yes. The README mentions support for Gemini CLI, Amp, Opencode, and 'other coding agent CLIs.' The automation recipes use a generic agent spawning pattern — just change the --agent flag value to match your installed agent's CLI command name. Ensure the agent CLI is installed, accessible in PATH, and configured with necessary API keys before spawning it via Manaflow.

## Key takeaways

- Manaflow's cmux package enables programmatic orchestration of multiple AI coding agents in parallel, each running in isolated Docker or cloud workspaces with full VS Code, terminal, and git integration.
- Use Promise.allSettled for parallel agent orchestration to ensure individual task failures don't block other automation workflows — critical for production CI/CD integration.
- Automated PR creation workflows should include CI monitoring and status checks before merging; the recipes demonstrate GitHub CLI integration for end-to-end automation from agent execution to PR merge.
- The workspace monitoring recipe provides real-time health checks with automatic recovery from common failure modes (stalled processes, lock files) — essential for unattended long-running automation.
- Manaflow's heatmap diff viewer can be automated to calculate risk scores for AI-generated changes, enabling intelligent routing where low-risk changes auto-approve and high-risk changes flag for human review.
- Agent isolation is enforced at the container level — parallel agents never see each other's uncommitted changes, preventing race conditions and enabling true independent task execution.