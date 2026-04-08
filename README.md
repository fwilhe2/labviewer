# CKA Hands-on Lab Framework

This project provides a lightweight, "zero-install" environment for practicing **Certified Kubernetes Administrator (CKA)** style lab exercises. It separates the lab content (stored in JSON) from the presentation layer (an HTML/JS viewer), allowing for a progressive learning experience where hints and solutions are revealed only when needed.

## 🚀 How It Works

1. **Generate:** Create or obtain a Lab JSON file following the schema below.
2. **Render:** Paste the JSON into the **Lab Viewer** (the HTML file provided in this repo).
3. **Break:** Follow the **Environment Setup** instructions to create a "broken" state in your Kubernetes cluster.
4. **Fix:** Troubleshoot the issue using the provided hints as a guide.
5. **Verify:** Use the solution steps and terminal commands to check your work.

---

## 🛠 The JSON Schema

Every lab must adhere to this specific structure to ensure compatibility with the viewer. **Note:** To prevent spoilers, all hints and solution steps must be **Base64 encoded**.

```json
{
  "id": "unique-lab-id",
  "title": "Clear Title of the Task",
  "difficulty": "easy | medium | hard",
  "tags": ["troubleshooting", "rbac", "networking"],
  "question": {
    "description": "What is broken and what needs to be fixed?",
    "expected_outcome": "The specific state that defines success."
  },
  "environment": {
    "type": "kubernetes",
    "provider": "sandbox",
    "initial_state": "Brief description of the starting point."
  },
  "setup": {
    "instructions": ["Step 1", "Step 2"],
    "scripts": [
      { "name": "setup.sh", "content": "kubectl commands here" }
    ],
    "artifacts": [
      { "type": "file", "name": "broken.yaml", "content": "YAML content here" }
    ]
  },
  "hints": [
    { "id": "h1", "text_b64": "QmFzZTY0IEVuY29kZWQgSGludA==" }
  ],
  "solution": {
    "steps_b64": ["QmFzZTY0IFN0ZXAx", "QmFzZTY0IFN0ZXAy"],
    "commands_b64": ["a3ViZWN0bCBnZXQgcG9kcw=="]
  },
  "verification": {
    "type": "command",
    "command": "kubectl check command",
    "success_criteria": "expected output string"
  }
}
```

---

## 🖥 The Lab Viewer

The `lab-viewer.html` is a standalone tool that handles the following:

* **JSON Parsing:** Validates and loads your lab data.
* **Setup Visualization:** Renders manual instructions, setup scripts, and YAML artifacts for easy copy-pasting.
* **Base64 Decoding:** Decodes hints and solutions on-the-fly when the user clicks "Reveal."
* **Progressive Reveal:** Keeps the solution hidden while you work through the problem.

---

## 📝 Creating New Labs

To create a new lab, you can use an LLM (like Gemini) with the following prompt:

```markdown
You are an expert Kubernetes instructor creating hands-on CKA-style lab exercises.

Generate a SINGLE lab in JSON format. The output must be ONLY valid JSON. Do not include explanations, comments, markdown, or any extra text.

Follow this EXACT schema:

{
"id": string,
"title": string,
"difficulty": "easy" | "medium" | "hard",
"tags": [string],

"question": {
"description": string,
"expected_outcome": string
},

"environment": {
"type": "kubernetes",
"provider": "sandbox",
"initial_state": string
},

"setup": {
"instructions": [string],
"scripts": [
{
"name": string,
"content": string
}
],
"artifacts": [
{
"type": "file",
"name": string,
"content": string
}
]
},

"hints": [
{
"id": string,
"text_b64": string
}
],

"solution": {
"steps_b64": [string],
"commands_b64": [string]
},

"verification": {
"type": "command",
"command": string,
"success_criteria": string
}
}

Requirements:

1. The lab must be Kubernetes-focused (CKA-level difficulty).
2. The task should involve real troubleshooting or configuration (e.g., broken deployment, networking issue, RBAC, storage, etc.).
3. The setup MUST create a broken or incomplete state using scripts and/or YAML artifacts.
4. The setup.scripts.content must contain valid shell commands (e.g., kubectl apply).
5. The setup.artifacts.content must contain valid Kubernetes YAML where applicable.
6. The question must clearly describe the problem without revealing the solution.
7. Provide 2–4 hints.
8. ALL hints MUST be Base64-encoded (text_b64).
9. ALL solution steps MUST be Base64-encoded (steps_b64).
10. ALL solution commands MUST be Base64-encoded (commands_b64).
11. Do NOT include any plain text solutions or hints anywhere.
12. Ensure all Base64 values decode into meaningful, correct instructions.
13. Commands must be realistic kubectl or shell commands.
14. The verification.command must correctly determine success (e.g., checking pod status, resource existence, etc.).
15. The JSON must be syntactically valid.

Encoding rules:

* Use standard Base64 encoding (RFC 4648).
* Do NOT include line breaks inside encoded strings.
* Encode plain UTF-8 text only.

Example encoding:

"Check pod status" → "Q2hlY2sgcG9kIHN0YXR1cw=="

Final rule:

Output ONLY the JSON object. No markdown. No code blocks. No explanation.
```

### Encoding Tool

If you are writing labs manually, you can encode your strings using the terminal:

```bash
echo -n "Check the pod logs for RBAC errors" | base64
```
