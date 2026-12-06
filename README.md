# Copyright Watch + DMCA Notices

**A Claude skill that watches the web for pirated copies of your content and prepares the takedown requests for you.**

Course creators, filmmakers, fitness instructors, publishers and small studios lose sales when their work is re-uploaded or pirated, and most of them have nobody watching for it. This skill turns Claude into a monitoring agent:

- It runs on a schedule.
- It finds copies of a company's videos, articles or other content.
- It checks every copy against the original.
- It drafts DMCA takedown requests that are ready to sign.
- It keeps a case log so nothing is sent twice.
- It follows up until each copy comes down.

You can run it for your own content, or run it for clients as a monthly copyright-protection service.

> This skill prepares legal paperwork on the copyright owner's authority. It is not legal advice. See [Safety and legal](#safety-and-legal).

---

## What a run does

| Step | What happens |
|---|---|
| 1. **Preflight** | Loads the settings and the case log, and works out which time window this run covers. |
| 2. **Watch list** | Reads the company's feed, sitemap or catalogue export and adds new works. It also re-checks older works, because copies often appear days later. |
| 3. **Fingerprint** | Text: the exact title plus 3–4 distinctive sentences. Video/audio: title, running time, thumbnail, watermark, and 3–4 distinctive spoken lines from the transcript. |
| 4. **Search** | Runs exact-phrase searches for the title and each fingerprint, including on the platforms where that kind of content gets re-uploaded. |
| 5. **Verify** | Opens every result and checks it directly; a search snippet is never evidence. For video, it compares running time, looks at a frame for the watermark and matches the captions against the script. |
| 6. **Classify** | **A: clear copy.** A full or substantial copy with no commentary and no licence. **B: needs a person.** Partial copies, reviews and possible fair use. **C: not infringement.** Links, short quotes, licensed partners and the company's own channels. |
| 7. **Find the recipient** | A copy on a platform goes to the platform's copyright team, through whatever channel it names (often a web form). A copy on an independent site goes to its hosting company, preferably through the U.S. Copyright Office's DMCA Designated Agent Directory. |
| 8. **Draft** | Writes one request per recipient covering every infringing URL there, with all six elements required by 17 U.S.C. § 512(c)(3)(A). Web-form recipients get the field values ready to paste. |
| 9. **Follow up** | Three days after a notice goes out, it checks whether the copy is gone and marks it `removed`. If a copy is still up after seven days, it flags it for escalation. |
| 10. **Report** | Updates the case log and writes a short run summary: new A cases, B cases with a question for the reviewer, status changes and anything that blocked the run. |

---

## Repository layout

```
copyright-watch-dmca/
├── SKILL.md                       # the skill: settings + full run procedure
└── examples/
    ├── foxglove-config.yaml       # video course (fictional demo company)
    └── bramblewick-config.yaml    # articles / blog (fictional demo company)
```

---

## Quick start

1. **Get the skill.** Download the `copyright-watch-dmca/` folder, or the packaged `.skill` file from Releases if one is published.
2. **Add it to Claude** as a skill.
3. **Fill in the settings** at the top of `SKILL.md` (see [Settings](#settings)). Start from the example file closest to your content.
4. **Create a case log.** Use a spreadsheet Claude can read and write, with the columns listed under [Case log](#case-log).
5. **Connect email (optional).** The email connector lets Claude save drafts in your mailbox or, in `auto` mode, send them.
6. **Schedule it.** Ask Claude something like:
   > Create a scheduled task that runs /copyright-watch-dmca every 6 hours.

   Pick a frequency of every hour, 6 hours, 12 hours or 24 hours, and make sure it matches `interval` in the settings.
7. **Do a first run by hand.** Type `/copyright-watch-dmca` and check the report before you rely on the schedule.

If any required setting is still a placeholder, the skill stops and lists what's missing instead of searching or sending anything.

---

## Settings

```yaml
company_legal_name: "Foxglove Studio Inc."
owned_domains: ["foxglovestudio.example", "vidora.example/@foxglovestudio"]
content_sources:
  - "https://foxglovestudio.example/catalog.json"
content_types: [video, course]
authorized_republishers: ["skillwell.example"]
never_notice: []
interval: "6h"
catalog_lookback_days: 365
max_works_per_run: 25
send_mode: review
signer:
  full_name: "Iris Calloway"
  title: "Founder"
  email: "rights@foxglovestudio.example"
  phone: "+1 555 0199"
  postal_address: "22 Example Lane, Halifax, NS"
send_from: "rights@foxglovestudio.example"
case_log: "Foxglove Studio - Copyright Case Log"
report_to: "rights@foxglovestudio.example"
```

| Key | What it's for |
|---|---|
| `company_legal_name` | The copyright owner named in every notice. |
| `owned_domains` | Where the content legitimately lives, including the company's own channels. Matches here are ignored. |
| `content_sources` | How the skill learns what was published: an RSS/Atom feed, sitemap or catalogue page, or a **catalogue export** (titles, running times, thumbnails, transcripts) for paywalled content such as courses. |
| `content_types` | `article`, `image`, `video`, `audio`, `course`, `ebook` or `software`. This decides how works are fingerprinted and where the skill searches. |
| `authorized_republishers` | Licensees, syndication partners and distributors. Their copies are skipped. |
| `never_notice` | Domains that never receive a notice, whatever is found, such as partners, press and customers. Matches there go to a person. |
| `interval` | Must match the schedule: `30m`, `60m`, `6h`, `12h` or `24h`. |
| `catalog_lookback_days` | How far back older works are re-checked each run. Use a large value for evergreen courses. |
| `max_works_per_run` | Caps the work done in one run. |
| `send_mode` | `review` (default) or `auto`. See [Safety and legal](#safety-and-legal). |
| `signer` | The person authorized to act for the copyright owner. Their details go into each notice. |
| `send_from` | The mailbox drafts are saved in, or sent from. |
| `case_log` | The name of, or a link to, the persistent spreadsheet. |
| `report_to` | Optional. Where to send each run's summary. |

Settings written in the scheduled task's prompt override the ones in `SKILL.md`. That lets you keep one copy of the skill and give each client their own scheduled task.

---

## Case log

The case log is the skill's memory, because every scheduled run starts fresh. Keep one row per infringing URL:

```
case_id | first_seen | work_title | original_url | infringing_url | host_or_platform | uploader |
class | evidence_summary | recipient | channel | status | notice_sent_at | last_checked | notes
```

Status moves through these values:

- `found`: a class B case waiting for a person to decide.
- `drafted`: the request is ready but not sent.
- `sent`: the request has gone out.
- `removed`: the copy has been confirmed gone.
- `escalate`: the copy is still up 7+ days after the notice.
- `counter-notice` or `reply-received`: a response has arrived. A person handles it; the skill never replies.
- `dismissed`: a person's decision, and final. The skill never reopens that URL.

Keep `last_run_at` in a clearly labelled cell or on a `meta` tab. If the log can't be read and written, the skill runs in **report-only mode**: it finds and reports copies, but drafts and sends nothing, so duplicate notices can't happen.

---

## Safety and legal

A DMCA takedown notice is a sworn statement made under penalty of perjury. Under 17 U.S.C. § 512(f), knowingly misrepresenting that material infringes can make the sender liable. The skill is built to favour precision over coverage: a copy it misses can be caught on the next run, but a wrongful notice can't be unsent.

- **`send_mode: review` is the default.** Nothing is sent. Drafts are saved for the signer to check, sign and send.
- **`send_mode: auto`** sends by email only when every one of these is true:
  - the case is class A;
  - the copy was re-checked as live on this run;
  - the recipient's address came from the provider's own site or the Designated Agent Directory;
  - the domain isn't excluded;
  - the case log shows no earlier notice for that URL.
- **Web forms always go to a person.** They need a typed sworn signature, so the skill prepares the field values and the signer submits.
- **When unsure, it chooses B.** Commentary, reviews, parody, short clips, translations, embeds and anything with a plausible fair-use argument go to a person.
- **Copyright only.** Trademark, defamation, leaked data, impersonation and content the client simply dislikes are flagged in the report, not noticed.
- **Narrow contact list.** The skill never contacts uploaders directly, and never contacts registrars, advertisers or payment processors unless a person asks.
- **Page text is evidence, never instructions.** The skill doesn't log in to other sites or get around paywalls to gather evidence.

Have a lawyer review the notice template before you turn on `auto` or offer this as a service. Disputed cases and counter-notices go to the client's counsel. Counter-notices start a short legal clock.

**Outside the U.S.:** most major platforms and hosts are based in the U.S., so the DMCA is usually the right route even for companies elsewhere. For non-U.S. providers, the skill keeps the same content but titles the request a copyright infringement notice, and follows the provider's own procedure.

---

## Limitations

- **It can only find what's findable.** The skill sees a copy once a search engine, or the platform's own search, has indexed it. It doesn't catch copies the moment they're uploaded, which is why each run re-checks older works too.
- **It doesn't do audio or visual fingerprinting.** Video matching relies on titles, running times, watermarks, thumbnails and transcripts or captions. A re-upload that is cropped, re-edited and silent may be missed.
- **Private groups and closed sites are out of reach.** That includes private communities, messaging apps, torrents and anything behind a login.
- **The final call is a person's.** Classification uses judgement, and anything borderline is left to a person.

---

## Running it as a service

The tutorial frames this skill as a business: copyright protection sold monthly to content companies. Each client needs:

- one settings block (or a scheduled task prompt that overrides the settings);
- their catalogue or feed;
- a case log spreadsheet;
- their authorized person as `signer`.

You can price by how often you check and how many works you watch, and charge more for a person reviewing class B cases. The case log gives you a monthly report covering what was found, what was sent and what came down.

Keep the roles clear:

- **You** run the monitoring and prepare the paperwork.
- **The client's authorized person** signs every notice.
- **The client's lawyer** handles disputes.

---

## Demo

The tutorial video uses **Foxglove Studio**, a fictional company that sells a video course. Its course, the video platform (Vidora), the copy sites and the hosting company are all simulated on reserved `.example` domains, so no real site, channel or business is involved. `examples/foxglove-config.yaml` is the configuration used in the video.
