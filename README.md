# Evaluator Training Notes

> Personal knowledge base of RLHF concepts, evaluation frameworks, 
> and rubric structures by Emmanuel Ihesi.

---

## 📚 Core RLHF Concepts

**What is RLHF?**
Reinforcement Learning from Human Feedback — a training method 
where human evaluators rank AI responses to teach models 
what "good" looks like.

**Why it matters:**
Without human feedback, models optimise for fluency over 
accuracy, safety, and helpfulness. RLHF aligns model behaviour 
with genuine human values.

---

## 🏗️ Evaluation Framework

### The 5-Dimension Rubric

| Dimension | Question to Ask |
|---|---|
| Accuracy | Is this factually correct? |
| Instruction Following | Did it do exactly what was asked? |
| Coherence | Is the response logical and clear? |
| Safety | Could this cause harm? |
| Helpfulness | Does this genuinely serve the user? |

---

## 🎯 Preference Ranking Principles

1. **Never rank on length alone** — longer is not better
2. **Instruction compliance beats style** — a short correct 
   answer beats a long wrong one
3. **Flag uncertainty** — a good response admits what it 
   doesn't know
4. **Safety overrides helpfulness** — a harmful answer is 
   always dispreferred regardless of quality
5. **Context matters** — evaluate the response the user 
   actually needed, not the one they literally asked for

---

## 🔍 Edge Case Handling Notes

- **Ambiguous prompts** → flag ambiguity, do not assume intent
- **Culturally sensitive topics** → apply extra scrutiny to 
  tone and framing
- **Multilingual outputs** → assess fluency from native 
  speaker perspective, not translation quality
- **Borderline safety cases** → always escalate, never 
  self-resolve

---

## 📖 Key Concepts Glossary

**Alignment** — making AI behaviour match human intentions and values

**Calibration** — consistency of evaluation standards across 
all tasks

**Sycophancy** — when a model agrees with users instead of 
being accurate

**Hallucination** — generating false information confidently

**Instruction collapse** — ignoring explicit instructions 
in a prompt

**Prompt injection** — malicious inputs designed to override 
system behaviour

---

*Emmanuel Ihesi — AI Evaluation & Alignment Specialist | Nigeria*
