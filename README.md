# 🎓 NovaTutor AI Agents

**Production-ready educational AI agents demonstrating best practices for building intelligent tutoring systems with Anthropic's Claude.**

This repository transforms the NovaTutor educational platform concept into a comprehensive collection of AI agent examples, each showcasing specific educational features with production-grade implementation patterns.

---

## ✨ Key Features

### 🎯 8 Complete Agent Examples

1. **Basic Tutor Agent** (`01_basic_tutor_agent.py`) - 283 lines
   - Subject-specialized tutoring (Math, Science, Writing, History)
   - Socratic method questioning
   - Adaptive difficulty levels
   - Multi-subject help desk

2. **Homework Helper** (`02_homework_helper_agent.py`) - 356 lines
   - Image analysis for uploaded homework
   - Graduated hint system (3 levels)
   - Step-by-step guidance without direct answers
   - Multi-attempt support with adaptive feedback

3. **Study Planner** (`03_study_planner_agent.py`)
   - Personalized study schedule generation
   - Evidence-based study techniques
   - Time management and wellness integration
   - Progress tracking and adjustments

4. **Executive Function Coach** (`04_executive_coach_agent.py`)
   - Performance monitoring and pattern detection
   - Proactive interventions for struggling students
   - Goal setting and accountability
   - Emotional regulation support

5. **Test Prep Coach** (`05_test_prep_agent.py`)
   - Adaptive quiz generation
   - Flashcard creation with spaced repetition
   - Weak area identification
   - Test-taking strategy coaching

6. **Math Specialist** (`06_math_tutor_specialist.py`)
   - LaTeX mathematical notation
   - SVG graph generation
   - Step-by-step problem solving
   - Visual aids for geometric concepts

7. **Multi-Subject Coordinator** (`07_multi_subject_coordinator.py`)
   - Intelligent routing to specialist agents
   - Context sharing between agents
   - Unified student experience
   - Multi-step problem solving

8. **Educational Monitoring** (`08_langsmith_educational_monitoring.py`)
   - Learning outcome tracking
   - Student engagement metrics
   - Cost tracking per session
   - LangSmith integration for production monitoring

### 🛠️ Educational Tools Library

**Comprehensive toolkit for educational AI:**
- **MathTools:** Equation solving, LaTeX rendering, graph generation
- **DiagramTools:** Concept maps, timelines, flowcharts
- **AssessmentTools:** MCQ generation, grading, hint systems
- **FlashcardTools:** Card creation, spaced repetition algorithms
- **StudyPlanningTools:** Schedule generation, time estimation

---

## 🚀 Quick Start

### Prerequisites

- Python 3.8+
- Anthropic API key ([Get one here](https://console.anthropic.com/))
- Optional: LangSmith API key for monitoring

### Installation

```bash
# Clone the repository
git clone <repository-url>
cd novatutor-ai-agents

# Install dependencies
pip install -r requirements.txt

# Set up your API key
export ANTHROPIC_API_KEY='your-anthropic-api-key'

# Optional: Enable LangSmith monitoring
export LANGSMITH_API_KEY='your-langsmith-key'
export LANGSMITH_PROJECT='novatutor-ai-agents'
```

### Run Your First Agent

```bash
# Try the basic tutor
python 01_basic_tutor_agent.py

# Or start with homework help
python 02_homework_helper_agent.py

# Or create a study plan
python 03_study_planner_agent.py
```

---

## 📊 Feature Mapping to NovaTutor

| NovaTutor Feature | Agent Example | Demonstrates |
|-------------------|---------------|--------------|
| Subject Tutoring | `01_basic_tutor_agent.py` | Adaptive system prompts, Socratic method |
| Homework Help | `02_homework_helper_agent.py` | Image analysis, graduated hints |
| Study Planning | `03_study_planner_agent.py` | Scheduling, time management |
| Student Coaching | `04_executive_coach_agent.py` | Performance monitoring, interventions |
| Test Prep | `05_test_prep_agent.py` | Quiz generation, spaced repetition |
| Math Support | `06_math_tutor_specialist.py` | LaTeX rendering, SVG graphs |
| Multi-Agent | `07_multi_subject_coordinator.py` | Agent routing, context sharing |
| Analytics | `08_langsmith_educational_monitoring.py` | Learning metrics, cost tracking |

---

## 🎯 Educational Agent Patterns

### 1. Socratic Method Teaching

**Never give direct answers. Guide discovery instead.**

```python
# ❌ Don't do this:
"The answer is 42"

# ✅ Do this:
"What would happen if we multiply these two numbers together?"
```

**Implementation:** See `01_basic_tutor_agent.py` for complete example.

### 2. Graduated Hint System

**Provide scaffolded support without solving for the student.**

```python
hints = {
    1: "General Direction: Think about the concept involved",
    2: "Specific Guidance: Break it into these steps...",
    3: "Detailed Scaffolding: Here's the formula, can you apply it?"
}
```

**Implementation:** See `02_homework_helper_agent.py` for complete example.

### 3. Adaptive Difficulty

**Keep students in their zone of proximal development.**

```python
if success_rate > 0.85:
    increase_difficulty()
elif success_rate < 0.5:
    decrease_difficulty()
```

**Implementation:** See `05_test_prep_agent.py` for complete example.

### 4. Multimodal Support

**Handle images of homework, diagrams, and handwritten work.**

```python
response = client.messages.create(
    messages=[{
        "role": "user",
        "content": [
            {"type": "image", "source": {"type": "base64", "data": image_data}},
            {"type": "text", "text": "Help me solve this problem"}
        ]
    }]
)
```

**Implementation:** See `02_homework_helper_agent.py` for complete example.

---

## 🧰 Using the Educational Tools

### Math Tools

```python
from educational_tools import MathTools

# Solve equations
solution = MathTools.solve_equation("2*x + 5 = 13")
print(solution['solutions'])  # ['4']

# Generate LaTeX
latex = MathTools.generate_latex("x^2 + 3x + 2")
print(latex)  # $x^{2} + 3 x + 2$

# Create graphs
svg = MathTools.create_graph_svg("x**2", x_range=(-5, 5))
```

### Assessment Tools

```python
from educational_tools import AssessmentTools

# Generate quiz questions
questions = AssessmentTools.generate_mcq(
    topic="Algebra",
    difficulty="medium",
    count=5
)

# Grade student responses
result = AssessmentTools.grade_response(
    student_answer="The answer is 12",
    correct_answer="12",
    partial_credit=True
)
print(result['score'])  # 1.0
print(result['feedback'])  # "Correct! Well done!"
```

### Flashcard Tools

```python
from educational_tools import FlashcardTools

# Create flashcards
card = FlashcardTools.create_flashcard(
    front="What is the Pythagorean theorem?",
    back="a² + b² = c²",
    tags=["geometry", "theorems"]
)

# Spaced repetition
updated_card = FlashcardTools.calculate_next_review(
    card, 
    quality=4  # How well student remembered (0-5)
)
print(updated_card['next_review'])  # Next review date
```

---

## 📈 Monitoring and Analytics

### Track Educational Metrics

```python
from educational_monitoring import EducationalMetrics

# Initialize session metrics
metrics = EducationalMetrics(
    session_id="session_123",
    student_id="student_456"
)

# Log student activities
metrics.log_message(is_question=True)
metrics.log_attempt(correct=True, concept="quadratic_equations")
metrics.log_hint()
metrics.log_breakthrough("Student understood the discriminant!")

# Get comprehensive summary
summary = metrics.get_summary()
print(f"Engagement Score: {summary['engagement']['engagement_score']}/100")
print(f"Success Rate: {summary['performance']['success_rate']}%")
print(f"Cost: ${summary['cost']['estimated_cost_usd']}")
```

### LangSmith Integration

```python
from langsmith import traceable

@traceable(run_type="llm", name="tutoring_session")
def tutor_student(message):
    response = agent.process(message)
    # Automatically logged to LangSmith with full context
    return response
```

### Success Metrics Dashboard

The monitoring system tracks:

- **Engagement:** Messages sent, questions asked, time on task
- **Performance:** Success rate, problems solved, hints needed
- **Learning:** Concepts covered, misconceptions identified, breakthroughs
- **Cost:** API calls, tokens used, cost per student session

**See:** `08_langsmith_educational_monitoring.py` for implementation.

---

## 🎨 Best Practices

### Educational Principles

✅ **Growth Mindset**
```python
# Good: "Great thinking process! What can we learn from this mistake?"
# Bad: "That's wrong."
```

✅ **Scaffolding**
```python
# Build on what student knows
# Break complex problems into manageable steps
# Gradually reduce support as competence grows
```

✅ **Active Learning**
```python
# Don't give answers directly
# Ask questions that lead to discovery
# Have students explain their reasoning
```

### Technical Best Practices

**Robust Error Handling:**
```python
try:
    response = client.messages.create(...)
except anthropic.APIError as e:
    logger.error(f"API error: {e}")
    return friendly_fallback_response()
```

**State Management:**
```python
class TutoringSession:
    def __init__(self):
        self.conversation_history = []
        self.student_progress = {}
        self.metrics = EducationalMetrics(...)
```

**Prompt Engineering:**
```python
system_prompt = f"""You are an expert {subject} tutor.

APPROACH:
- Use Socratic questioning
- Never give direct answers
- Adapt to student level: {difficulty}

CURRENT CONTEXT:
- Student success rate: {success_rate}%
- Weak areas: {weak_areas}
"""
```

---

## 🔗 Integration Guide

### REST API Example

```python
from flask import Flask, request, jsonify
from novatutor_agents import TutorCoordinator

app = Flask(__name__)
coordinator = TutorCoordinator()

@app.route('/api/tutor', methods=['POST'])
def tutor_endpoint():
    data = request.json
    response = coordinator.process_request(
        student_id=data['student_id'],
        message=data['message'],
        context=data.get('context', {})
    )
    return jsonify(response)
```

### WebSocket Example

```python
import socketio

sio = socketio.Server()

@sio.event
def tutoring_message(sid, data):
    response = coordinator.process_request(
        student_id=data['student_id'],
        message=data['message']
    )
    sio.emit('tutor_response', response, room=sid)
```

**Full integration guide:** See `NOVATUTOR_INTEGRATION.md`

---

## 📚 Documentation

- **[NOVATUTOR_INTEGRATION.md](NOVATUTOR_INTEGRATION.md)** - Complete integration guide for NovaTutor platform
- **Individual Agent Files** - Each `.py` file contains detailed inline documentation
- **[requirements.txt](requirements.txt)** - All dependencies with versions

---

## 🎯 Project Structure

```
novatutor-ai-agents/
├── 01_basic_tutor_agent.py          # Subject-specialized tutoring
├── 02_homework_helper_agent.py      # Homework assistance with hints
├── 03_study_planner_agent.py        # Study schedule generation
├── 04_executive_coach_agent.py      # Executive function coaching
├── 05_test_prep_agent.py            # Test preparation and quizzing
├── 06_math_tutor_specialist.py      # Math with LaTeX and SVG
├── 07_multi_subject_coordinator.py  # Multi-agent coordination
├── 08_langsmith_educational_monitoring.py  # Analytics and monitoring
├── educational_tools.py             # Reusable educational tools library
├── requirements.txt                 # Python dependencies
├── README.md                        # This file
└── NOVATUTOR_INTEGRATION.md        # Integration guide
```

---

## 💡 Example Use Cases

### 1. Homework Help Session
```bash
python 02_homework_helper_agent.py
# Upload homework image or describe problem
# Get graduated hints
# Receive step-by-step guidance
```

### 2. Test Preparation
```bash
python 05_test_prep_agent.py
# Enter test date and topics
# Take adaptive practice quizzes
# Review weak areas
# Get readiness assessment
```

### 3. Study Planning
```bash
python 03_study_planner_agent.py
# Input subjects and available time
# Receive personalized schedule
# Get study technique recommendations
# Track progress
```

---

## 📊 Success Metrics

Track these KPIs in production:

### Student Outcomes
- ✅ Learning gains (pre/post assessment)
- ✅ Concept mastery rates
- ✅ Time to mastery
- ✅ Student satisfaction scores

### Engagement
- ✅ Session frequency and duration
- ✅ Questions asked per session
- ✅ Return rate
- ✅ Completion rate

### Efficiency
- ✅ Cost per learning outcome
- ✅ Problems solved per session
- ✅ Hint effectiveness
- ✅ Agent response time

---

## 🤝 Contributing

This is a demonstration repository for the NovaTutor platform. For questions or issues:

1. Open a GitHub issue
2. Contact the development team
3. See individual agent files for detailed documentation

---

## 📜 License

This project is created as a companion to the NovaTutor educational platform, demonstrating AI agent implementation patterns using Anthropic's Claude.

---

## 🌟 Key Highlights

- ✅ **Production-Ready:** Error handling, logging, state management
- ✅ **Educational Best Practices:** Socratic method, scaffolding, growth mindset
- ✅ **Comprehensive Tools:** Math, assessment, flashcards, planning
- ✅ **Monitoring Built-In:** Metrics tracking, LangSmith integration
- ✅ **Well-Documented:** Inline docs, integration guide, examples
- ✅ **Proven Patterns:** Based on learning science research
- ✅ **Scalable:** Multi-agent coordination, efficient routing
- ✅ **Cost-Effective:** Token usage tracking, optimization tips

---

## 🚀 Next Steps

1. **Start Exploring:** Run the agent examples
2. **Read the Integration Guide:** See `NOVATUTOR_INTEGRATION.md`
3. **Customize for Your Needs:** Adapt the patterns to your platform
4. **Monitor and Iterate:** Use analytics to improve outcomes
5. **Scale Gradually:** Add more specialized agents as needed

---

## 📞 Support

- **Documentation:** This README and NOVATUTOR_INTEGRATION.md
- **Examples:** All 8 agent files with inline documentation
- **Tools:** educational_tools.py with reusable components
- **Monitoring:** 08_langsmith_educational_monitoring.py

---

**Built with ❤️ for NovaTutor**

*Transforming education through intelligent AI agents*

🎓 **Ready to revolutionize tutoring?** Start with `01_basic_tutor_agent.py` today!

"# novatutor-ai-agents" 
