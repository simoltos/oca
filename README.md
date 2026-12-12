# OCA

OCA is a small terminal agent written in C. Use models from OpenAI, Kimi, and
DeepSeek in the same terminal interface. Press `Alt+K` or `Alt+L` to cycle
through available models, or use `/model` to pick one and set its reasoning
level.

## Quick start

To build OCA on Linux, you need a C11 compiler, Make, and the development
libraries for libcurl, cJSON, and OpenSSL's libcrypto.

```sh
git clone https://github.com/simoltos/oca.git
cd oca
make oca
./oca models
./oca -m deepseek-flash
```

`./oca models` lists the models built into your copy of OCA. Replace
`deepseek-flash` with any model ID you have access to. If OCA needs
credentials, it prompts you for a Kimi Code or DeepSeek API key or gives
you a link to sign in to OpenAI in your browser.

OCA uses the current directory as its workspace. Use `-C /path/to/project`
to work somewhere else. Press `?` when the input is empty to see keyboard
shortcuts.

## Install and configure

```sh
make install
```

This installs the executable at `~/.local/bin/oca` and the
[manual](manual/SKILL.md) as a skill at `~/.oca/skills/oca-manual/`.
Set `PREFIX` to change the executable's installation prefix or `MANUALDIR`
to choose where to install the manual.

- **Models and aliases** — Set model aliases and display preferences in
  `~/.oca/config.json`. See [commands and configuration](manual/references/commands.md).
- **Sessions** — Save a conversation and resume it later. See
  [interactive use](manual/references/interactive.md) for controls and
  [conversations](manual/references/conversations.md) for session management.
- **Browser tools** — Web search and page visits require Firefox 140 or newer.
  OCA uses a separate Firefox profile and leaves the browser open when it
  exits. See [tool requirements](manual/references/conversations.md#tools).

## Security

OCA runs tools with its own process permissions and provides no sandbox.
Run OCA in an isolated environment if you need to restrict access to files
or the network.

## Roadmap

I'd like to ship OCA as part of a Linux distribution with local models
available out of the box so it can also work offline. The quick start above
uses a hosted model.

## Development

Run `make test` from the repository root.

Licensed under the [MIT License](LICENSE).
