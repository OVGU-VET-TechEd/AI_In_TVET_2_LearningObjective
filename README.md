# Empowering Teachers with AI
## Co-Designing Learning Analytics for Personalized Instruction

**AI in International Technical and Vocational Education and Training**

Tanya Nazaretsky, Carmel Bar, Michal Walter & Giora Alexandron  
LAK22 – 12th International Learning Analytics and Knowledge Conference

---

## 1. The Problem

### One classroom — different learners

In a blended-learning environment, students do not necessarily struggle with the same concepts.

A teacher may have:

- 25–30 students
- different levels of prior knowledge
- different misconceptions
- different learning speeds
- limited time to analyze learning data

### The question

> **Can AI help teachers understand these differences and translate them into instructional action?**

---

## 2. Why This Matters for ITVET

In Technical and Vocational Education and Training, personalization is particularly relevant.

Students enter vocational programmes with very different:

- educational backgrounds
- practical experience
- prior technical knowledge
- language abilities
- learning needs
- occupational goals

A teacher therefore needs more than a simple **"student is doing well / student is doing poorly"** indicator.

They need information that answers:

> **"What does this learner need, and what should I do about it?"**

---

## 3. What the Researchers Wanted to Do

The authors explored how AI-supported learning analytics could help science teachers personalize instruction.

The system attempted to identify:

**Students with similar learning difficulties**

↓

**Explain why these students were grouped together**

↓

**Help the teacher design different learning sequences**

The important part is the final step.

### Data → Explanation → Pedagogical decision

---

## 4. How the AI System Worked

The system used students' **item-level responses**.

In other words, it did not only look at a final score.

It examined patterns in how students answered individual learning items.

### Q Matrix

A **Q Matrix** connects assessment items with the knowledge components or skills needed to answer them.

For example:

| Question | Concept A | Concept B | Concept C |
|---|---:|---:|---:|
| Q1 | ✓ | | |
| Q2 | ✓ | ✓ | |
| Q3 | | ✓ | ✓ |
| Q4 | | | ✓ |

This gives the system information about **what students may be struggling with**, rather than only whether they got an answer wrong.

---

## 5. Stage 1 — Talk to Teachers

The researchers first interviewed teachers.

They asked questions such as:

- When would personalized instruction actually be useful?
- What information do teachers need?
- How do teachers currently identify different learner needs?
- How should learning analytics fit into existing teaching practices?

### Important principle

The researchers did **not** begin with:

> "Here is our AI. How can teachers use it?"

Instead, they began with:

> **"What do teachers actually need?"**

---

## 6. Stage 2 — Co-Design the Tool

The researchers developed a mock-up using a clustering approach.

The AI identified groups of students with similar learning difficulties.

But there was a problem:

### A cluster is not automatically meaningful to a teacher.

For example:

> **Cluster 3: 17 students**

is technically informative.

But a teacher needs something closer to:

> **"These students appear to have difficulty distinguishing between concepts A and B. They may benefit from a short review activity before moving to the next topic."**

The teachers therefore helped determine **how the system should explain the clusters.**

---

## 7. Stage 3 — The Experiment

Teachers were divided into two conditions.

### Group A

Received:

**Student clusters**

### Group B

Received:

**Student clusters + automatically generated pedagogical explanations**

The researchers then compared the learning sequences designed by the teachers.

### The key question

Would explanations help teachers turn analytics into better instructional decisions?

---

## 8. The Main Finding

### Yes — explanations mattered.

Teachers who received **explainable clusters** designed learning sequences that addressed the needs of different student groups more effectively.

This suggests that:

> **The usefulness of learning analytics depends not only on detecting patterns, but also on helping teachers interpret those patterns.**

The algorithm identifies a pattern.

The explanation makes the pattern **pedagogically usable**.

---

## 9. The Important Distinction

### Prediction ≠ Pedagogy

An AI system can tell us:

> "These 12 students belong to the same cluster."

But that does not automatically tell a teacher:

> "What should I teach them next?"

This paper connects the two.

### AI

Finds patterns in learning data.

### Explainability

Translates those patterns into understandable information.

### Teacher

Uses professional knowledge to decide what to do.

---

## 10. Teacher + AI

The paper therefore presents a different model of educational AI.

Not:

```text
AI
 ↓
Instruction