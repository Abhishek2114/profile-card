# The Eval Lab · Abhishek Singh

**AI Quality Reviewer (LLM Engineer + Evaluator)**

[Live portfolio](https://abhishek2114.github.io/profile-card/) · [Selected work](https://abhishek2114.github.io/profile-card/#work) · [Playground](https://abhishek2114.github.io/profile-card/#playground)

I build and evaluate LLM systems, from fine-tuning and adversarial evaluations to retrieval, agents and voice applications. This portfolio brings together my project results, evaluation methods and engineering experience.

## Explore the work

| Project | What to look for |
| --- | --- |
| Sentinel Triage | Log anomaly detection with 0.97 precision and 0.85 recall |
| CodeGuardian AI | A shared schema for ten log sources and streamed incident analysis |
| Voice Agent Platform | About one second of median reply latency, with phone calling in simulation mode |
| InvoiceRL | A comparison of baseline, LoRA SFT and GRPO on 200 held-out invoices |

Select a project to read its case study. **More projects** opens four additional examples.

## Try the playground

Type `help` in the terminal, then try `whoami`, `skills`, `projects`, `experience` or `contact`. Use `theme` and `sound` to change preferences and `clear` to reset the terminal. The arrow keys recall commands and Tab completes them.

**Try to break me** checks prompts against local rules. **Verify claims** illustrates hallucination detection with a deliberately false example. Both demos are scripted and run in the browser. The scroll gauge illustrates a team-reported accuracy improvement from 20% to 47.56%.

| Shortcut | Action |
| --- | --- |
| K, Ctrl+K or Cmd+K | Open the command palette |
| T | Switch between deep space and paper themes |
| F | Flip the contact badge to reveal the LinkedIn QR code |
| Esc | Close a dialog |

## Run locally

Open [index.html](index.html) in a browser, or serve the repository locally with Python 3.

```sh
git clone https://github.com/Abhishek2114/profile-card.git
cd profile-card
python3 -m http.server 8000 --bind 127.0.0.1
```

Visit [localhost on port 8000](http://127.0.0.1:8000/). No package installation, build step or API key is required.

## How it works

- A single HTML file contains the CSS, JavaScript, embedded fonts and SVG graphics.
- Canvas draws the wireframe knot and starfield. The starfield pauses off-screen and stays still when reduced motion is enabled.
- The GitHub section uses the public REST API to fetch repository counts and recent activity. It needs an internet connection and handles rate limits.
- GitHub Pages publishes the repository root from the `main` branch.

[LinkedIn](https://linkedin.com/in/abhishek-singh-313b84268) · [GitHub](https://github.com/Abhishek2114) · [Contact](https://abhishek2114.github.io/profile-card/#contact)
