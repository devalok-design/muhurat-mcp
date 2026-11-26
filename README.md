# Muhurat MCP server

Vedic muhurta and panchang timing for AI assistants, computed from astronomy.

Muhurat answers "when should I do this?" for a date and a place: auspicious windows for a meeting,
a signing, a launch, a purchase or a journey; whether a specific moment is all right and why; the
full daily panchang; Rahu Kaal and the other inauspicious periods; hora and choghadiya schedules;
festival dates; and upcoming eclipses. Every timing is computed from the sun's and planets' real
positions for that place, not copied from another almanac.

- Website: https://muhurat.day
- MCP endpoint: `https://muhurat.day/mcp`
- Plain-text setup for agents: https://muhurat.day/setup
- Built by [Devalok](https://devalok.in)

**About this repository.** The engine source is private. This repository documents the public,
hosted server: how to connect, what each tool does, and the metadata the MCP directories read.
There is nothing to install or run from here.


## Connect

The server is hosted. You only need the URL.

| | |
|---|---|
| Endpoint | `https://muhurat.day/mcp` |
| Transport | Streamable HTTP |
| Auth | None. No account, no API key, no sign-in |
| Data | Stateless. Birth details, if you give them, are used for that one call and never stored |
| Tools | All read-only |

### Claude Code

```bash
claude mcp add --transport http muhurat https://muhurat.day/mcp
```

Add `--scope user` to make it available in every project. The [`.mcp.json`](.mcp.json) in this
repository is the same server in project-scope form, ready to copy into your own project.

### Claude (web and desktop)

Customize, then Connectors, then **+ Add**, then **Add custom connector**. Name it Muhurat, paste
`https://muhurat.day/mcp`, and choose **No sign in**. Free plans allow one custom connector. On Team
and Enterprise plans an Owner adds it first under Organization settings, then Connectors.

### Cursor

In `~/.cursor/mcp.json` (all projects) or `.cursor/mcp.json` (one project):

```json
{
  "mcpServers": {
    "muhurat": { "url": "https://muhurat.day/mcp" }
  }
}
```

Or open the install link:
`cursor://anysphere.cursor-deeplink/mcp/install?name=muhurat&config=eyJ1cmwiOiJodHRwczovL211aHVyYXQuZGF5L21jcCJ9`

### VS Code (GitHub Copilot)

Run **MCP: Add Server**, choose **HTTP**, and paste the URL. Or add to `.vscode/mcp.json`:

```json
{
  "servers": {
    "muhurat": { "type": "http", "url": "https://muhurat.day/mcp" }
  }
}
```

### ChatGPT (web)

Plugins, then **+**, then **Add custom MCP server**, and paste the URL. OpenAI makes custom MCP
servers available on Business and Enterprise/Edu plans; Pro can connect servers with read-only tools.

### Any other MCP client

Add a remote server with the streamable HTTP transport pointing at `https://muhurat.day/mcp`.


## Tools

Location is `location_lat`, `location_lon` and `tz` (an IANA zone such as `Asia/Kolkata`). When it
is omitted the server uses Lucknow, India. Dates are `YYYY-MM-DD`; `datetime_local` is
`YYYY-MM-DD HH:MM` in the place's local time; years 1900 to 2052.

| Tool | What it answers | Arguments (required in bold) |
|---|---|---|
| `find_auspicious_windows` | Ranked good windows for an activity, on one day or across up to 31 | **activity**, **date**, location, `days`, birth, `direction` |
| `check_time` | Is this moment all right? If not, the next clean window | **datetime_local**, **activity**, location, birth, `direction` |
| `explain_recommendation` | Why a moment is good or bad, factor by factor | **datetime_local**, **activity**, location, birth, `direction` |
| `get_panchang` | The whole day: sunrise, moonrise, tithi, nakshatra, yoga, karana with end times, kaalas, Abhijit, choghadiya | **date**, location |
| `get_inauspicious_periods` | Rahu Kaal, Gulika, Yamaganda, Ardhaprahara, Kala, plus Abhijit | **date**, location |
| `get_hora_schedule` | Daytime planetary hours, benefic or malefic | **date**, location |
| `get_choghadiya_schedule` | The eight daytime choghadiya parts, good or avoid | **date**, location |
| `festival_dates` | The date of each major Hindu festival in a year | `year`, location, `janmashtami_school`, `ekadashi_sampradaya` |
| `get_next_eclipse` | Upcoming eclipses, their nakshatra, local visibility, what they block | location, `count` |

- **activity**: `meeting`, `sign`, `deal`, `launch`, `money`, `purchase`, `hiring`, `travel`.
  Anything else is scored as general.
- **direction** (travel): `north`, `south`, `east` or `west`. Switches on the Disha Shool and
  Panchaka-South checks.
- **birth** (optional): `birth_date`, `birth_time`, `birth_place_tz`, `birth_lat`, `birth_lon`. Adds
  the personal factors Tarabala and Chandrashtama. You do not need to know your nakshatra; the server
  derives it.

Also exposed: the resource `muhurat://glossary` (a plain-language definition of every term the tools
return) and the prompt `getting_started`.

Full argument tables and descriptions: [docs/tools.md](docs/tools.md).


## Example prompts

- "Good time for a meeting Thursday in Lucknow?"
- "Is 3pm tomorrow ok to sign a contract in Mumbai?"
- "Why is 11am a bad time?"
- "I'm driving north from Delhi next week. Which day is best?"
- "What is Rahu Kaal today in London?"
- "When is Diwali in 2027?"
- "When is the next eclipse, and can I see it from Pune?"


## Scope

Built for founder-style decisions: meetings, signing, deals, launches, money, purchases, hiring and
travel. Marriage matching, vastu and samskara ceremonies are deliberately out of scope, and the
server says so rather than answering.


## Method and verification

- **Astronomy, computed.** Sunrise and sunset from the NOAA algorithm; planetary positions from
  Skyfield with the JPL DE421 ephemeris, bundled with the server. Tithi, nakshatra, yoga, karana,
  rashi and lagna come from those positions for the exact place and moment.
- **Rules from primary texts.** Every rule traces to a classical source, chiefly Kalaprakasika
  (Iyer, 1917), with Surya Siddhanta for the astronomy. Where a source and its translation
  disagree, the Sanskrit outranks the translation.
- **A verdict is gated, not averaged.** Hard stops (Rahu Kaal, Vishti karana, Amavasya, Vyatipata
  and Vaidhriti yoga, gandanta, a visible eclipse) settle a moment on their own; no number of good
  factors argues past them.
- **Ayanamsa.** The default is a derived true-Chitra (Spica held at 180 degrees, recomputed for each
  date). It sits about 86 arc-seconds from DrikPanchang's by design; Lahiri and Drik are selectable.
- **Checked against independent references.** The astronomy is cross-checked against astropy
  offline and DrikPanchang online, eclipses against NASA's eclipse canon, and the rulebook is pinned
  by regression tests that run on every change.

Read more: [How it works](https://muhurat.day/learn/how-it-works) and
[the engine, in detail](https://muhurat.day/engine.html).


## Disclaimer

Muhurat is an informational, traditional muhurta reference. It is not professional (financial,
legal, medical) advice, and it makes no scientific claim. Timings may differ from other panchangs
because traditions use different conventions (the sunrise definition, the ayanamsa). Use at your own
discretion. [Terms](https://muhurat.day/terms), [Privacy](https://muhurat.day/privacy).


## License

The documentation in this repository is licensed under
[Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE). The Muhurat service and
engine are not covered by this license.
