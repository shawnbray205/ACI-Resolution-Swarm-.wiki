<html><head></head><body><h1>LangSmith Workflow Creation Guide: Step-by-Step Upload Instructions</h1>
<h2>Overview</h2>
<p>To create the ACI workflow in LangSmith, you need to upload specific files and configurations in a particular order. LangSmith supports workflow creation through several methods:</p>
<ol>
<li><strong>Direct Code Upload</strong> (Python files)</li>
<li><strong>Dataset Upload</strong> (JSON/CSV for evaluation)</li>
<li><strong>Hub Integration</strong> (for reusable prompts)</li>
<li><strong>API Configuration</strong> (for deployment)</li>
</ol>
<p>Below is the <strong>exact sequence</strong> of what to upload and where.</p>
<hr>
<h2>Phase 1: Project Foundation Setup</h2>
<h3>Step 1.1: Create the LangSmith Project</h3>
<p><strong>Location</strong>: LangSmith Web UI → Projects → Create New Project</p>
<p><strong>Configuration</strong>:</p>
<pre><code class="language-yaml">Project Name: aci-techsupport-prototype-v1
Description: Production-grade Agentic Collaborative Intelligence system
Tags: 
  - aci-architecture
  - multi-agent-system
  - production-grade
  - technical-support
</code></pre>
<hr>
<h3>Step 1.2: Upload Environment Configuration</h3>
<p><strong>File Name</strong>: <code>.env</code></p>
<p><strong>Location</strong>: Root of your project directory</p>
<p><strong>Contents</strong>:</p>
<pre><code class="language-bash"># LangSmith Configuration
LANGCHAIN_TRACING_V2=true
LANGCHAIN_PROJECT=aci-techsupport-prototype-v1
LANGCHAIN_ENDPOINT=https://api.smith.langchain.com
LANGCHAIN_API_KEY=your_langsmith_api_key_here

# LLM Provider Keys
ANTHROPIC_API_KEY=your_anthropic_key_here
OPENAI_API_KEY=your_openai_key_here

# Optional: Tool Integration Keys
DATADOG_API_KEY=your_datadog_key_here
GITHUB_TOKEN=your_github_token_here
</code></pre>
<p><strong>Action</strong>: Do NOT upload this to LangSmith directly (contains secrets). Keep local and load via <code>python-dotenv</code>.</p>
<hr>
<h2>Phase 2: Core Code Files Upload</h2>
<h3>Step 2.1: Main Workflow File</h3>
<p><strong>File Name</strong>: <code>aci_workflow.py</code></p>
<p><strong>Purpose</strong>: Main executable that defines the complete ACI system</p>
<p><strong>Contents</strong>: This is the primary file you'll run. Upload this to your repository/deployment system.</p>
<pre><code class="language-python">"""
ACI Resolution Swarm - Main Workflow
File: aci_workflow.py

This is the primary entry point for the ACI system.
Run this file to execute the complete Resolution Swarm.
"""

import os
import json
from datetime import datetime
from typing import Dict, List, Optional
from dotenv import load_dotenv

# LangChain imports
from langchain_anthropic import ChatAnthropic
from langchain.agents import AgentExecutor, create_structured_chat_agent
from langchain.tools import Tool
from langchain.prompts import ChatPromptTemplate, MessagesPlaceholder
from langchain.callbacks import LangChainTracer

# LangGraph imports
from langgraph.graph import StateGraph, END
from typing import TypedDict, Annotated
import operator

# LangSmith imports
from langsmith import Client
from langsmith.evaluation import evaluate

# Load environment variables
load_dotenv()

# Verify LangSmith connection
print("🔗 Connecting to LangSmith...")
print(f"Project: {os.getenv('LANGCHAIN_PROJECT')}")
print(f"Tracing: {os.getenv('LANGCHAIN_TRACING_V2')}")

#############################################
# IMPORT YOUR AGENT MODULES
#############################################
from agents.log_sentinel import create_log_sentinel_executor
from agents.repo_archeologist import create_repo_archeologist_executor
from agents.knowledge_broker import create_knowledge_broker_executor
from agents.synthesizer import create_synthesizer
from reliability.circuit_breaker import AgentCircuitBreaker
from reliability.budget_controller import BudgetController
from reliability.confidence_gating import route_by_confidence

#############################################
# SWARM STATE DEFINITION
#############################################
class ResolutionSwarmState(TypedDict):
    """Shared context for the Resolution Swarm"""
    # Input
    ticket_id: str
    ticket_description: str
    severity: str
    session_id: str
    
    # Agent Outputs
    log_analysis: Annotated[List[dict], operator.add]
    git_analysis: Annotated[List[dict], operator.add]
    knowledge_analysis: Annotated[List[dict], operator.add]
    
    # Synthesis
    final_diagnosis: dict
    recommended_fix: str
    confidence_aggregate: float
    requires_human_approval: bool
    
    # Observability
    reasoning_chain: Annotated[List[str], operator.add]
    cost_tracking: dict
    execution_time_seconds: float

#############################################
# SWARM NODE FUNCTIONS
#############################################

def log_sentinel_node(state: ResolutionSwarmState) -&gt; ResolutionSwarmState:
    """Execute Log Sentinel analysis with circuit breaker protection"""
    print("\n🔍 LOG SENTINEL ACTIVATING...")
    start_time = datetime.now()
    
    try:
        executor = create_log_sentinel_executor()
        breaker = AgentCircuitBreaker("log_sentinel")
        
        result = breaker.call_agent(executor, {
            "input": f"""Analyze this incident:
            Ticket: {state['ticket_id']}
            Description: {state['ticket_description']}
            Session ID: {state.get('session_id', 'Not provided')}
            
            Provide detailed log analysis in JSON format."""
        })
        
        # Parse output
        output = json.loads(result['output']) if isinstance(result.get('output'), str) else result.get('output', {})
        
        state['log_analysis'] = [output]
        state['reasoning_chain'] = [f"Log Sentinel: {output.get('reasoning', 'No reasoning provided')}"]
        
        elapsed = (datetime.now() - start_time).total_seconds()
        print(f"✅ Log Sentinel completed in {elapsed:.2f}s")
        
    except Exception as e:
        print(f"❌ Log Sentinel failed: {e}")
        state['log_analysis'] = [{"error": str(e), "confidence_score": 0.0}]
        state['reasoning_chain'] = [f"Log Sentinel: FAILED - {str(e)}"]
    
    return state

def repo_archeologist_node(state: ResolutionSwarmState) -&gt; ResolutionSwarmState:
    """Execute Git blame analysis"""
    print("\n📚 REPO ARCHEOLOGIST ACTIVATING...")
    start_time = datetime.now()
    
    try:
        executor = create_repo_archeologist_executor()
        breaker = AgentCircuitBreaker("repo_archeologist")
        
        # Extract context from previous agents
        context = ""
        if state.get('log_analysis'):
            log_data = state['log_analysis'][0]
            affected_service = log_data.get('affected_service', '')
            context = f"Log analysis identified: {affected_service}"
        
        result = breaker.call_agent(executor, {
            "input": f"""Analyze code changes related to this issue:
            Ticket: {state['ticket_id']}
            Description: {state['ticket_description']}
            {context}
            
            Identify recent commits that may have introduced this problem."""
        })
        
        output = json.loads(result['output']) if isinstance(result.get('output'), str) else result.get('output', {})
        
        state['git_analysis'] = [output]
        state['reasoning_chain'].append(f"Repo Archeologist: {output.get('reasoning', '')}")
        
        elapsed = (datetime.now() - start_time).total_seconds()
        print(f"✅ Repo Archeologist completed in {elapsed:.2f}s")
        
    except Exception as e:
        print(f"❌ Repo Archeologist failed: {e}")
        state['git_analysis'] = [{"error": str(e), "confidence_score": 0.0}]
        state['reasoning_chain'].append(f"Repo Archeologist: FAILED - {str(e)}")
    
    return state

def knowledge_broker_node(state: ResolutionSwarmState) -&gt; ResolutionSwarmState:
    """Search historical knowledge base"""
    print("\n📖 KNOWLEDGE BROKER ACTIVATING...")
    start_time = datetime.now()
    
    try:
        executor = create_knowledge_broker_executor()
        breaker = AgentCircuitBreaker("knowledge_broker")
        
        result = breaker.call_agent(executor, {
            "input": f"""Search for similar past incidents:
            Current issue: {state['ticket_description']}
            
            Find historical tickets with similar errors and their resolutions."""
        })
        
        output = json.loads(result['output']) if isinstance(result.get('output'), str) else result.get('output', {})
        
        state['knowledge_analysis'] = [output]
        state['reasoning_chain'].append(f"Knowledge Broker: {output.get('reasoning', '')}")
        
        elapsed = (datetime.now() - start_time).total_seconds()
        print(f"✅ Knowledge Broker completed in {elapsed:.2f}s")
        
    except Exception as e:
        print(f"❌ Knowledge Broker failed: {e}")
        state['knowledge_analysis'] = [{"error": str(e), "confidence_score": 0.0}]
        state['reasoning_chain'].append(f"Knowledge Broker: FAILED - {str(e)}")
    
    return state

def synthesis_node(state: ResolutionSwarmState) -&gt; ResolutionSwarmState:
    """Synthesize all findings into final diagnosis"""
    print("\n🧠 SYNTHESIZER ACTIVATING...")
    start_time = datetime.now()
    
    try:
        synthesizer = create_synthesizer()
        
        synthesis_input = {
            "log_findings": state.get('log_analysis', [{}])[0],
            "git_findings": state.get('git_analysis', [{}])[0],
            "knowledge_findings": state.get('knowledge_analysis', [{}])[0]
        }
        
        final_diagnosis = synthesizer.synthesize(synthesis_input)
        
        state['final_diagnosis'] = final_diagnosis
        state['recommended_fix'] = final_diagnosis.get('recommended_fix', '')
        state['confidence_aggregate'] = final_diagnosis.get('confidence', 0.0)
        state['requires_human_approval'] = final_diagnosis.get('requires_human_approval', True)
        state['reasoning_chain'].append(f"Synthesizer: {final_diagnosis.get('reasoning', '')}")
        
        elapsed = (datetime.now() - start_time).total_seconds()
        state['execution_time_seconds'] = elapsed
        print(f"✅ Synthesis completed in {elapsed:.2f}s")
        
    except Exception as e:
        print(f"❌ Synthesis failed: {e}")
        state['final_diagnosis'] = {"error": str(e)}
        state['requires_human_approval'] = True
    
    return state

#############################################
# BUILD THE LANGGRAPH WORKFLOW
#############################################

def create_resolution_swarm():
    """Build and compile the Resolution Swarm workflow"""
    
    workflow = StateGraph(ResolutionSwarmState)
    
    # Add nodes
    workflow.add_node("log_sentinel", log_sentinel_node)
    workflow.add_node("repo_archeologist", repo_archeologist_node)
    workflow.add_node("knowledge_broker", knowledge_broker_node)
    workflow.add_node("synthesis", synthesis_node)
    
    # Define edges (sequential for now, can be made parallel)
    workflow.set_entry_point("log_sentinel")
    workflow.add_edge("log_sentinel", "repo_archeologist")
    workflow.add_edge("repo_archeologist", "knowledge_broker")
    workflow.add_edge("knowledge_broker", "synthesis")
    workflow.add_edge("synthesis", END)
    
    return workflow.compile()

#############################################
# MAIN EXECUTION FUNCTION
#############################################

def run_aci_resolution_swarm(ticket_data: dict) -&gt; dict:
    """
    Execute the complete ACI Resolution Swarm
    
    Args:
        ticket_data: Dictionary with ticket_id, description, severity, session_id
    
    Returns:
        Dictionary with diagnosis, fix recommendation, confidence, and metadata
    """
    
    print("="*80)
    print("🚀 ACI RESOLUTION SWARM - EXECUTION START")
    print(f"📋 Ticket: {ticket_data.get('ticket_id', 'UNKNOWN')}")
    print(f"⚠️  Severity: {ticket_data.get('severity', 'UNKNOWN')}")
    print("="*80)
    
    # Initialize budget controller
    budget = BudgetController(
        task_id=ticket_data.get('ticket_id', 'UNKNOWN'),
        budget_usd=10.0
    )
    
    # Initialize state
    initial_state = ResolutionSwarmState(
        ticket_id=ticket_data.get('ticket_id', 'UNKNOWN'),
        ticket_description=ticket_data.get('description', ''),
        severity=ticket_data.get('severity', 'P2_HIGH'),
        session_id=ticket_data.get('session_id', ''),
        log_analysis=[],
        git_analysis=[],
        knowledge_analysis=[],
        final_diagnosis={},
        recommended_fix="",
        confidence_aggregate=0.0,
        requires_human_approval=True,
        reasoning_chain=[],
        cost_tracking={"budget_usd": 10.0, "spent_usd": 0.0},
        execution_time_seconds=0.0
    )
    
    try:
        # Create and execute the swarm
        swarm = create_resolution_swarm()
        final_state = swarm.invoke(initial_state)
        
        # Apply confidence gating
        action_level = route_by_confidence({
            'confidence_score': final_state['confidence_aggregate']
        })
        
        # Build result
        result = {
            "ticket_id": final_state['ticket_id'],
            "status": "RESOLVED" if action_level.value == "AUTONOMOUS" else "REQUIRES_APPROVAL",
            "root_cause": final_state['final_diagnosis'].get('root_cause', 'Unknown'),
            "recommended_fix": final_state['recommended_fix'],
            "confidence": final_state['confidence_aggregate'],
            "action_level": action_level.value,
            "execution_time_seconds": final_state['execution_time_seconds'],
            "reasoning_chain": final_state['reasoning_chain'],
            "cost_tracking": budget.transaction_log,
            "timestamp": datetime.now().isoformat(),
            "agent_outputs": {
                "log_sentinel": final_state.get('log_analysis', [{}])[0],
                "repo_archeologist": final_state.get('git_analysis', [{}])[0],
                "knowledge_broker": final_state.get('knowledge_analysis', [{}])[0]
            }
        }
        
        print("\n" + "="*80)
        print("✅ ACI RESOLUTION SWARM - EXECUTION COMPLETE")
        print("="*80)
        print(f"\n📋 ROOT CAUSE: {result['root_cause']}")
        print(f"🔧 RECOMMENDED FIX: {result['recommended_fix']}")
        print(f"📊 CONFIDENCE: {result['confidence']:.2f}")
        print(f"🎯 ACTION LEVEL: {result['action_level']}")
        print(f"⏱️  EXECUTION TIME: {result['execution_time_seconds']:.2f}s")
        
        return result
        
    except Exception as e:
        print(f"\n❌ SWARM EXECUTION FAILED: {e}")
        return {
            "status": "FAILED",
            "error": str(e),
            "escalate": True,
            "timestamp": datetime.now().isoformat()
        }

#############################################
# CLI ENTRY POINT
#############################################

if __name__ == "__main__":
    # Test with sample ticket
    test_ticket = {
        "ticket_id": "TEST-001",
        "severity": "P1_CRITICAL",
        "description": "PaymentService throwing NullPointerException affecting 47 users",
        "session_id": "sess-8f2a4c"
    }
    
    result = run_aci_resolution_swarm(test_ticket)
    
    # Print formatted result
    print("\n\n📄 FULL DIAGNOSTIC REPORT:")
    print(json.dumps(result, indent=2))
</code></pre>
<p><strong>Action</strong>: This is your main file. Save locally and run to test.</p>
<hr>
<h3>Step 2.2: Agent Module Files</h3>
<p>Create a directory structure like this:</p>
<pre><code>aci-project/
├── aci_workflow.py          # Main file above
├── .env                      # Environment variables
├── requirements.txt          # Dependencies
├── agents/
│   ├── __init__.py
│   ├── log_sentinel.py
│   ├── repo_archeologist.py
│   ├── knowledge_broker.py
│   └── synthesizer.py
├── reliability/
│   ├── __init__.py
│   ├── circuit_breaker.py
│   ├── budget_controller.py
│   └── confidence_gating.py
├── tools/
│   ├── __init__.py
│   ├── log_query_tool.py
│   ├── git_blame_tool.py
│   └── knowledge_search_tool.py
└── datasets/
    └── golden_test_cases.json
</code></pre>
<p><strong>File: <code>agents/log_sentinel.py</code></strong></p>
<pre><code class="language-python">"""
Log Sentinel Agent - Observability Specialist
Analyzes error logs and identifies anomalies
"""

from langchain_anthropic import ChatAnthropic
from langchain.agents import AgentExecutor, create_structured_chat_agent
from langchain.prompts import ChatPromptTemplate, MessagesPlaceholder
from tools.log_query_tool import get_log_query_tool

def create_log_sentinel_executor() -&gt; AgentExecutor:
    """Factory function to create Log Sentinel agent"""
    
    PROMPT = ChatPromptTemplate.from_messages([
        ("system", """You are the Log Sentinel, a specialized diagnostic agent.

**YOUR ROLE:**
- Parse error logs and extract structured diagnostic information
- Identify error patterns and anomalies
- Correlate timestamps across distributed services
- Extract stack traces

**CONSTRAINTS:**
- You identify WHERE problems occur, NOT how to fix them
- Output ALWAYS as diagnostic report, NEVER a solution
- Cite specific log entries with timestamps
- If confidence &lt; 0.70, state uncertainty explicitly

**OUTPUT FORMAT:**
Always return valid JSON with these fields:
{
  "error_signature": "...",
  "affected_service": "...",
  "first_occurrence": "timestamp",
  "frequency": number,
  "affected_endpoints": [...],
  "stack_trace": "...",
  "correlation_id": "...",
  "confidence_score": 0.0-1.0,
  "reasoning": "step-by-step analysis"
}"""),
        ("human", "{input}"),
        MessagesPlaceholder(variable_name="agent_scratchpad"),
    ])
    
    llm = ChatAnthropic(
        model="claude-sonnet-4-20250514",
        temperature=0.1,
        max_tokens=4000
    )
    
    tools = [get_log_query_tool()]
    
    agent = create_structured_chat_agent(llm=llm, tools=tools, prompt=PROMPT)
    
    return AgentExecutor(
        agent=agent,
        tools=tools,
        verbose=True,
        max_iterations=5,
        handle_parsing_errors=True,
        return_intermediate_steps=True
    )
</code></pre>
<p><strong>File: <code>reliability/circuit_breaker.py</code></strong></p>
<pre><code class="language-python">"""
Circuit Breaker Pattern Implementation
Prevents cascading failures from faulty agents
"""

from datetime import datetime, timedelta
from enum import Enum

class CircuitState(Enum):
    CLOSED = "CLOSED"
    OPEN = "OPEN"
    HALF_OPEN = "HALF_OPEN"

class AgentCircuitBreaker:
    """Circuit breaker for agent reliability"""
    
    def __init__(self, agent_id: str, failure_threshold: int = 3, timeout_seconds: int = 300):
        self.agent_id = agent_id
        self.failure_threshold = failure_threshold
        self.timeout = timedelta(seconds=timeout_seconds)
        self.failure_count = 0
        self.state = CircuitState.CLOSED
        self.last_failure_time = None
    
    def call_agent(self, agent_executor, input_data: dict):
        """Execute agent with circuit breaker protection"""
        
        if self.state == CircuitState.OPEN:
            if self._should_attempt_reset():
                self.state = CircuitState.HALF_OPEN
                print(f"⚡ {self.agent_id}: HALF_OPEN (testing recovery)")
            else:
                raise Exception(f"Circuit OPEN for {self.agent_id}")
        
        try:
            result = agent_executor.invoke(input_data)
            self._on_success()
            return result
        except Exception as e:
            self._on_failure(e)
            raise
    
    def _on_success(self):
        if self.state == CircuitState.HALF_OPEN:
            self.state = CircuitState.CLOSED
            print(f"✅ {self.agent_id}: CLOSED (recovered)")
        self.failure_count = 0
    
    def _on_failure(self, error: Exception):
        self.failure_count += 1
        self.last_failure_time = datetime.now()
        
        if self.failure_count &gt;= self.failure_threshold:
            self.state = CircuitState.OPEN
            print(f"🚨 CIRCUIT BREAKER OPEN: {self.agent_id}")
    
    def _should_attempt_reset(self) -&gt; bool:
        if not self.last_failure_time:
            return False
        return (datetime.now() - self.last_failure_time) &gt; self.timeout
</code></pre>
<p><strong>Action</strong>: Create all these files in the directory structure shown above.</p>
<hr>
<h2>Phase 3: Dataset Upload to LangSmith</h2>
<h3>Step 3.1: Create Golden Test Dataset</h3>
<p><strong>File Name</strong>: <code>datasets/golden_test_cases.json</code></p>
<p><strong>Contents</strong>:</p>
<pre><code class="language-json">[
  {
    "inputs": {
      "ticket_id": "TEST-001",
      "severity": "P1_CRITICAL",
      "description": "PaymentService throwing NullPointerException affecting 47 users",
      "session_id": "sess-8f2a4c"
    },
    "outputs": {
      "root_cause": "Library dependency mismatch in payment-gateway-sdk v3.1",
      "recommended_fix": "Rollback payment-gateway-sdk from v3.1 to v3.0",
      "confidence": 0.90,
      "resolution_time_estimate": "5 minutes",
      "requires_human_approval": true
    }
  },
  {
    "inputs": {
      "ticket_id": "TEST-002",
      "severity": "P2_HIGH",
      "description": "Dashboard loading slowly for EMEA users - avg load time 8.2s (baseline 1.5s)",
      "session_id": "sess-2f9a1b"
    },
    "outputs": {
      "root_cause": "Database connection pool exhaustion in eu-west-1",
      "recommended_fix": "Increase connection pool size from 50 to 100",
      "confidence": 0.78,
      "requires_human_approval": true
    }
  },
  {
    "inputs": {
      "ticket_id": "TEST-003",
      "severity": "P3_MEDIUM",
      "description": "User reports 'Export to PDF' button grayed out",
      "session_id": "sess-7c4d3a"
    },
    "outputs": {
      "root_cause": "Feature flag 'pdf_export_v2' not enabled for this account",
      "recommended_fix": "Enable feature flag for user account",
      "confidence": 0.95,
      "requires_human_approval": false
    }
  }
]
</code></pre>
<h3>Step 3.2: Upload Dataset to LangSmith</h3>
<p><strong>Method 1: Via LangSmith UI</strong></p>
<ol>
<li>Go to LangSmith UI → Datasets tab</li>
<li>Click "Create Dataset"</li>
<li>Name: <code>aci-golden-test-cases-v1</code></li>
<li>Description: "Golden evaluation dataset for ACI Resolution Swarm - contains verified incident diagnoses"</li>
<li>Upload <code>golden_test_cases.json</code></li>
</ol>
<p><strong>Method 2: Via Python Script</strong></p>
<p><strong>File Name</strong>: <code>upload_dataset.py</code></p>
<pre><code class="language-python">"""
Upload Golden Dataset to LangSmith
Run this once to create the evaluation dataset
"""

from langsmith import Client
import json

client = Client()

# Load dataset
with open('datasets/golden_test_cases.json', 'r') as f:
    test_cases = json.load(f)

# Create dataset
dataset_name = "aci-golden-test-cases-v1"

try:
    dataset = client.create_dataset(
        dataset_name=dataset_name,
        description="Golden evaluation dataset for ACI Resolution Swarm"
    )
    print(f"✅ Created dataset: {dataset_name}")
    
    # Upload examples
    for i, case in enumerate(test_cases):
        client.create_example(
            dataset_id=dataset.id,
            inputs=case["inputs"],
            outputs=case["outputs"]
        )
        print(f"  Added example {i+1}/{len(test_cases)}")
    
    print(f"\n✅ Dataset uploaded successfully!")
    print(f"   Total examples: {len(test_cases)}")
    
except Exception as e:
    print(f"❌ Error uploading dataset: {e}")
</code></pre>
<p><strong>Action</strong>: Run <code>python upload_dataset.py</code></p>
<hr>
<h2>Phase 4: Evaluation Script Upload</h2>
<p><strong>File Name</strong>: <code>run_evaluation.py</code></p>
<pre><code class="language-python">"""
LangSmith Evaluation Runner
Evaluates the ACI system against golden dataset
"""

from langsmith import Client
from langsmith.evaluation import evaluate
from aci_workflow import run_aci_resolution_swarm
import json

client = Client()

# Define evaluators
def faithfulness_evaluator(run, example):
    """Check if claims are grounded in sources"""
    reasoning = run.outputs.get('reasoning_chain', [])
    has_citations = any('TECH-' in str(r) or 'commit' in str(r) for r in reasoning)
    
    return {
        "key": "faithfulness",
        "score": 1.0 if has_citations else 0.5,
        "comment": "Has citations" if has_citations else "Missing source citations"
    }

def answer_relevancy_evaluator(run, example):
    """Check if diagnosis matches expected"""
    expected = example.outputs.get('root_cause', '').lower()
    actual = run.outputs.get('root_cause', '').lower()
    
    # Simple keyword overlap
    expected_words = set(expected.split())
    actual_words = set(actual.split())
    overlap = len(expected_words &amp; actual_words)
    
    score = min(1.0, overlap / max(len(expected_words), 1))
    
    return {
        "key": "answer_relevancy",
        "score": score,
        "comment": f"Keyword overlap: {overlap}/{len(expected_words)}"
    }

def confidence_calibration_evaluator(run, example):
    """Check confidence score accuracy"""
    expected_conf = example.outputs.get('confidence', 0.5)
    actual_conf = run.outputs.get('confidence', 0.0)
    
    diff = abs(expected_conf - actual_conf)
    score = max(0.0, 1.0 - (diff / 0.3))  # Allow 0.3 tolerance
    
    return {
        "key": "confidence_calibration",
        "score": score,
        "comment": f"Confidence diff: {diff:.2f}"
    }

# Run evaluation
if __name__ == "__main__":
    print("🧪 Starting ACI Evaluation...")
    
    results = evaluate(
        lambda inputs: run_aci_resolution_swarm(inputs),
        data="aci-golden-test-cases-v1",
        evaluators=[
            faithfulness_evaluator,
            answer_relevancy_evaluator,
            confidence_calibration_evaluator
        ],
        experiment_prefix="aci-eval",
        metadata={
            "version": "1.0",
            "architecture": "four-layer-aci",
            "date": "2025-12-12"
        }
    )
    
    print("\n📊 EVALUATION COMPLETE")
    print(f"Results: {results}")
</code></pre>
<p><strong>Action</strong>: Run <code>python run_evaluation.py</code> after workflow is working</p>
<hr>
<h2>Phase 5: Requirements File</h2>
<p><strong>File Name</strong>: <code>requirements.txt</code></p>
<pre><code class="language-txt"># Core LangChain
langchain==0.1.0
langchain-anthropic==0.1.0
langchain-openai==0.0.5
langchain-community==0.0.13

# LangSmith &amp; LangGraph
langsmith==0.0.77
langgraph==0.0.20

# Vector Store
chromadb==0.4.22

# Utilities
python-dotenv==1.0.0
pydantic==2.5.0
tiktoken==0.5.2
</code></pre>
<p><strong>Action</strong>: Run <code>pip install -r requirements.txt</code></p>
<hr>
<h2>Complete Upload Checklist</h2>
<p>Here's your <strong>exact upload/setup sequence</strong>:</p>
<h3>✅ Checklist</h3>
<ul>
<li>[ ] <strong>Step 1</strong>: Create LangSmith project via UI</li>
<li>[ ] <strong>Step 2</strong>: Create local directory structure (see Phase 2.2)</li>
<li>[ ] <strong>Step 3</strong>: Create <code>.env</code> file with API keys (keep local, don't upload)</li>
<li>[ ] <strong>Step 4</strong>: Create <code>requirements.txt</code> and run <code>pip install -r requirements.txt</code></li>
<li>[ ] <strong>Step 5</strong>: Create all agent files in <code>agents/</code> directory</li>
<li>[ ] <strong>Step 6</strong>: Create all reliability files in <code>reliability/</code> directory</li>
<li>[ ] <strong>Step 7</strong>: Create all tool files in <code>tools/</code> directory</li>
<li>[ ] <strong>Step 8</strong>: Create <code>aci_workflow.py</code> (main file)</li>
<li>[ ] <strong>Step 9</strong>: Create <code>datasets/golden_test_cases.json</code></li>
<li>[ ] <strong>Step 10</strong>: Run <code>python upload_dataset.py</code> to upload dataset to LangSmith</li>
<li>[ ] <strong>Step 11</strong>: Test workflow locally: <code>python aci_workflow.py</code></li>
<li>[ ] <strong>Step 12</strong>: Verify traces appear in LangSmith UI</li>
<li>[ ] <strong>Step 13</strong>: Run evaluation: <code>python run_evaluation.py</code></li>
<li>[ ] <strong>Step 14</strong>: Review results in LangSmith UI → Experiments tab</li>
</ul>
<hr>
<h2>What Gets Uploaded WHERE</h2>

File/Asset | Upload Location | Method
-- | -- | --
.env | LOCAL ONLY (never upload) | Create locally
requirements.txt | Local + Git repo | Manual
All .py files | Local + Git repo | Manual
golden_test_cases.json | LangSmith Datasets | upload_dataset.py or UI
Execution traces | LangSmith automatically | Happens when code runs
Evaluation results | LangSmith Experiments | run_evaluation.py


<hr>
<h2>Quick Start Commands</h2>
<p>Once you have all files in place:</p>
<pre><code class="language-bash"># 1. Install dependencies
pip install -r requirements.txt

# 2. Upload dataset to LangSmith
python upload_dataset.py

# 3. Test workflow locally
python aci_workflow.py

# 4. Run evaluation
python run_evaluation.py
</code></pre>
<hr>
<h2>Where to See Results in LangSmith</h2>
<p>After running the workflow:</p>
<ol>
<li><strong>Traces</strong>: LangSmith UI → Projects → <code>aci-techsupport-prototype-v1</code> → Traces</li>
<li><strong>Dataset</strong>: LangSmith UI → Datasets → <code>aci-golden-test-cases-v1</code></li>
<li><strong>Evaluation Results</strong>: LangSmith UI → Experiments → Filter by <code>aci-eval</code></li>
</ol>
<hr>
<h2>Summary</h2>
<p>You <strong>don't</strong> upload a single "workflow file" to LangSmith. Instead:</p>
<ol>
<li><strong>Code stays local</strong> (or in your Git repo)</li>
<li><strong>Datasets upload</strong> to LangSmith via script or UI</li>
<li><strong>Execution traces automatically</strong> appear in LangSmith when code runs</li>
<li><strong>Evaluation results</strong> appear after running evaluation script</li>
</ol>
<p>The key insight: <strong>LangSmith is an observability platform, not a code hosting platform</strong>. You run code locally, and LangSmith captures traces/evaluations.</p>
<p>Does this clarify what to upload? Let me know if you need any of the individual agent files (<code>log_sentinel.py</code>, etc.) fully written out!</p></body></html>