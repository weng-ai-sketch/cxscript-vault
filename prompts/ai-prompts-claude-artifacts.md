# 🤖 AI Prompts — Claude, Code & Artifacts
*Personal vault by Weng Torres | CXscript*

---

## 📌 HOW TO USE THIS FILE
- Save your best Claude prompts here
- Note what each one does and when to use it
- Update regularly as you discover new ones

---

## 1. CLAUDE SYSTEM PROMPTS

### LinkedIn Ghostwriter
**Use for:** Writing LinkedIn posts in your voice
```
[Paste your LinkedIn ghostwriter system prompt here]
```

### CX Rescue Agent
**Use for:** Antigravity hackathon / e-commerce CX agent
```
[Paste your CX Rescue Agent prompt here]
```

### Content Generator
**Use for:** Generating IG/TikTok/FB content ideas
```
[Paste your content generator prompt here]
```

---

## 2. CLAUDE ARTIFACTS

### Personal Finance Tracker
**What it does:** Tracks income, goals, allocations in Philippine Peso. Has CSV export.
**Status:** ✅ Built
**Notes:** React artifact — ask Claude to rebuild if needed

### IG DM Appointment Setter Playbook
**What it does:** Interactive script playbook for a video marketing agency
**Status:** ✅ Built
**Notes:** South Florida client — interactive format

### CXscript PDF Guide
**What it does:** "Stop Losing Customers" — A.C.E. and AEORS frameworks
**Status:** ✅ Built
**Notes:** Gumroad digital product

---

## 3. CLAUDE CODE SNIPPETS

### API Call — Basic Claude Message
**Use for:** Calling Claude API inside an artifact
```javascript
const response = await fetch("https://api.anthropic.com/v1/messages", {
  method: "POST",
  headers: {
    "Content-Type": "application/json",
  },
  body: JSON.stringify({
    model: "claude-sonnet-4-6",
    max_tokens: 1000,
    messages: [
      { role: "user", content: "Your prompt here" }
    ],
  })
});

const data = await response.json();
const text = data.content.map(i => i.text || "").join("\n");
```

### Parse JSON Response from Claude
```javascript
try {
  const text = data.content.map(i => i.text || "").join("\n");
  const clean = text.replace(/```json|```/g, "").trim();
  const parsed = JSON.parse(clean);
} catch (err) {
  console.error("Claude API error:", err);
}
```

---

## 4. USEFUL CLAUDE TIPS

- Always give Claude a **role** at the start of your prompt (ex. "You are a sales closer coach...")
- Use **XML tags** to structure complex prompts (`<context>`, `<instructions>`, `<format>`)
- Ask Claude to respond in **JSON only** when you need structured data
- For long tasks, break them into steps — Claude works better with clear instructions
- Save prompts that worked well — you can reuse and tweak them

---

## 5. TOOLS & PLATFORMS CONNECTED TO CLAUDE

| Tool | Use |
|------|-----|
| Canva MCP | Design inside Claude artifacts |
| GitHub | Save and version your prompts |
| Gumroad | Sell digital products built with Claude |
| GoHighLevel | CRM + funnel automation |
| Systeme.io | Email + funnel |

---

## 6. NOTES & IDEAS

- [ ] Build a prompt pack digital product for freelancers
- [ ] Create a Claude-powered CX chatbot for small businesses
- [ ] Add more artifacts to this vault as you build them

---

*Last updated: June 2026*
