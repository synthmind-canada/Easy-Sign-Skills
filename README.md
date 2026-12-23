# Easy Sign Skills

**New to Easy Sign's API? You don't need to install anything.** Paste these three lines into
Claude Code, Codex, Cursor or any AI that can run commands, then say what you need, for example:
"Get lease.pdf signed by Jane Lee, jane@example.com."

```text
Get my documents signed with Easy Sign.
First run: curl -sS https://www.easy-sign.ca/agent-guide.md and follow what it says.
My Easy Sign API key: es_live_...
```

Create your key in [API Keys](https://www.easy-sign.ca/settings/api-keys) (Pro plan), and you get
the same lines with the key already in place. The AI prepares a draft and gives you a link. You put
the signature boxes in place, check the names and email addresses, and select **Send**. Nobody is
emailed before that.

- The 3 steps: <https://www.easy-sign.ca/api-overview>
- The page your AI reads: <https://www.easy-sign.ca/agent-guide.md>
- API reference: <https://www.easy-sign.ca/docs/api>

## Already using these skills?

They keep working, and so does the key you use with them.

| Skill | What it does | Needs |
|---|---|---|
| [`easy-sign-send`](plugins/easy-sign/skills/easy-sign-send/SKILL.md) | Emails PDFs for signature as soon as you approve the plan: one PDF and one signer per request. | Node.js 20 or later, and an API key that can email people |
| [`easy-sign-verify`](plugins/easy-sign/skills/easy-sign-verify/SKILL.md) | Checks a signed document against Easy Sign's records by its Transaction ID. | Node.js 20 or later |

If you make a new key for `easy-sign-send`, turn on **Email people without me**. Keep that key in
your shell profile (`export EASY_SIGN_API_KEY="es_live_..."`), never in a chat or in a project file.

To update:

- Claude Code: `claude plugin update easy-sign@easy-sign`
- Codex: `codex plugin marketplace upgrade easy-sign`, then start Codex again
- Linked by hand: `git -C ~/Easy-Sign-Skills pull`

If a send fails, or Codex can't connect, see
[troubleshooting](plugins/easy-sign/skills/easy-sign-send/references/troubleshooting.md).

## Privacy

- `easy-sign-send` uploads each PDF to Easy Sign, which stores it and emails the signer.
  The response includes the signer's personal signing link; the script never prints or saves
  it, so the agent cannot open it by accident (opening it would record a visit by the signer).
- `easy-sign-verify` sends only the Transaction ID and the PDF's SHA-256 hash. The file stays
  on your computer.
- The API key is read from the environment and never written anywhere by these scripts.
  The results file keeps only a short hash of it, to notice when a different key is used.
- Plan files and their `.sent.json` results contain your clients' names and email addresses.
  Keep them out of git and shared folders.

## Development

```bash
npm test
```

The tests run the real scripts against a fake server; they need no network and no API key.
Set `EASY_SIGN_BASE_URL` (for example `http://localhost:3000`) to point both scripts somewhere
else. Only `https://` addresses and `localhost` are accepted.

## License

MIT
