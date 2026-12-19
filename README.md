# Abhishek Singh · AI/ML Engineer

**Python · Machine Learning · FastAPI**

**Live portfolio** · <https://profile-card-psi-woad.vercel.app/>

[Selected work](https://profile-card-psi-woad.vercel.app/#work) · [Playground](https://profile-card-psi-woad.vercel.app/#playground)

I build and evaluate LLM systems, from fine-tuning and adversarial evaluations to retrieval, agents and voice applications. This portfolio brings together my project results, evaluation methods and engineering experience.

I built this responsive profile card with OpenAI Codex and expanded it into a single-page portfolio. The **How it was built** timeline covers the original prompt, redesign, fixes and testing.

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

**Try to break me** checks prompts against local rules. **Verify claims** illustrates hallucination detection with a deliberately false example. Both demos are scripted and run in the browser. The About section shows a team-reported accuracy improvement from 20% to 47.56%.

| Shortcut | Action |
| --- | --- |
| K, Ctrl+K or Cmd+K | Open the command palette |
| T | Switch between deep space and paper themes |
| M | Toggle sound |
| F | Flip the contact badge to reveal the LinkedIn QR code |
| Esc | Close a dialog |

## Run locally

Open [index.html](index.html) in a browser, or run this command with Python 3 from the folder containing the file.

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Visit [localhost on port 8000](http://127.0.0.1:8000/). No package installation, build step or API key is required.

## How it works

- A single HTML file contains the CSS, JavaScript, embedded fonts and SVG graphics.
- Canvas draws the wireframe knot and starfield. The starfield pauses off-screen and stays still when reduced motion is enabled.
- The GitHub section uses the public REST API to fetch repository counts and recent activity. It needs an internet connection and handles rate limits.
- The profile card tilts up to 8° and tracks the pointer with a soft reflection. On touchscreens it floats gently. Reduced motion disables these effects.
- Theme and sound preferences persist in `localStorage`. Sound starts off. The Web Audio API synthesizes interaction cues after a user gesture. Reduced motion keeps sound off.
- The contact card lets visitors copy my email, download a vCard or scan a LinkedIn QR code.
- Vercel serves the live portfolio directly from `index.html`.

## Verify the page

Select **Self-check** in the footer to check theme storage, HTTPS links, horizontal overflow, GitHub API access and placeholder text. Each check reports PASS or FAIL. GitHub may fail if the browser is offline or the API rate limit has been reached.

For a quick manual test, switch themes and reload, open a project with the keyboard, then press Esc to return to its row. Try `contact` in the terminal and compare the email with the downloaded vCard.

During development I checked both themes at 375, 768 and 1280 pixels, tested keyboard navigation and simulated GitHub failures. I also tested audio in Chrome and Playwright WebKit, including muted and reduced-motion settings.

## Contact

[abhisheksinghrajput2124@gmail.com](mailto:abhisheksinghrajput2124@gmail.com)

[LinkedIn](https://linkedin.com/in/abhishek-singh-313b84268) · [GitHub](https://github.com/Abhishek2114) · [Contact](https://profile-card-psi-woad.vercel.app/#contact)
