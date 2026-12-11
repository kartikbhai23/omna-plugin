# FAQ

## Does Omna work offline, and is any data sent anywhere?

Omna runs as a small local proxy on your own machine (`127.0.0.1`, port 7788), and the masking happens there, so it does not need a cloud service to work. It masks secrets and personal data in your prompt before the prompt goes to the AI, so the AI never sees the real values. Nothing you type is sent to Omna: there is no Omna cloud collecting your prompts, and your requests go only to the provider you were already using, so the AI call itself still needs a connection. The one thing Omna sends is a count of installs and uninstalls (a random id and the version, nothing else); see [what Omna sends and to whom](../README.md#what-omna-sends-and-to-whom). To get started, follow the [quickstart in the README](../README.md).

## What happens while masking is paused?

Omna keeps running but masking is disabled, so secrets and personal data are NOT masked before being sent to the AI. The AI may see the raw values. Pausing is temporary — masking resumes when you unpause. While paused, a `paused.json` file is created (permissions 0600) to record when the pause started.

## What exactly gets masked?

Omna masks **secrets** (257 rules covering AWS, GitHub, Stripe, OpenAI, Anthropic, database URLs, JWTs, private keys, and more) and **personal data** (emails, phones, SSNs, 50 international ID formats, cards, IBANs, IPs, and names). Only what you send—your messages, attached files, and earlier chat turns—is checked, while the app's own instructions, tool list, and settings pass through untouched. See the [README overview](../README.md#omna--mask-it-prove-it) for details.

## Does Omna work on Windows?

Omna officially targets macOS (Apple Silicon) and Linux (`x86_64`/`aarch64`), so there is no native Windows installer. Windows users can run Omna inside WSL2 (Windows Subsystem for Linux) using the Linux install instructions. See [Install](../README.md#install-macos-apple-silicon-linux-x86_64aarch64) for supported platforms.

## Can I use Omna with custom or self-hosted AI providers?

Yes. Point any Anthropic- or OpenAI-compatible SDK app or agent at `http://127.0.0.1:7788` and configure your custom host. See [Custom AI hosts](custom-ai-hosts.md) for setup instructions.

## What if Omna masks something that isn't a secret (false positive)?

You can allowlist specific values or patterns so Omna stops masking them in future requests. See [Allowing false positives](allow-false-positive.md) for how to configure allowlists.
