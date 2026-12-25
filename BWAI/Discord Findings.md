# Discord Findings

**Repository:** `tradesense-krish/Motion-and-Sound-Prompt-Generator`  
**Purpose:** Cumulative research notebook for BetterWaifu Discord material. Capture findings as they are shared; do not reorganise the final motion/sound prompting methods until the Discord research phase is complete.

## Research rules

- Preserve the source channel, message date/author when available, and whether a statement is an official announcement, admin rule, community suggestion, or user-tested result.
- Separate platform capability announcements from prompting advice and from experimentally verified behaviour.
- Do not convert unverified claims into rules or proven techniques.
- Keep content/moderation rules separate from motion, camera, and sound-prompt engineering.
- Append future findings to this file; retain previous entries and correct them transparently if stronger evidence appears.

---

## 1. `#news` — platform announcements

**Source:** User-provided copy of the visible `#news` channel history.  
**Coverage represented:** 2024 through December 2026.  
**Evidence type:** Official channel announcements as pasted by the user. These are platform-reported capabilities, not independent tests.

### 1.1 Video generation and reference inputs

- **17 March 2025:** An upcoming video-generation feature was described as producing short 2–4 second videos from existing generated images. This is historical roadmap information, not confirmation of current limits.
- **20 August 2025:** Generator V2 was announced with a larger model selection and features including image-to-video and personalised character training.
- **9 May 2026:** Seedance 2.0 and Seedance 2.0 Fast were announced as available; Seedance 2.0 Fast was described as the new default video model.
- **9 May 2026:** Video generation was said to support reference-video input to guide motion/style, including combinations of a reference video, start image, and end image.
- **8 July 2026:** BWAI Spicy was announced as a video model specialised for NSFW video. The announcement listed a cost of 19 credits per second. This is platform/pricing information, not prompt syntax guidance.
- **10 July 2026:** KaraSueSmug Seedance 2 Mini was announced as a lower-cost Seedance 2 video option for quicker iterations. The announcement listed 6–12 credits per second depending on resolution.
- **26 November 2026:** MiniMax H3 was announced as a lower-cost video model with audio, 2–15 second duration, and support for up to 9 reference images and 3 clips. The announcement listed 480p generation at 4 credits/second and 960p HD upscale at 9 credits/second; it described the upscale as rebuilding the video.

**Prompting relevance:** Reference media may be useful for guiding motion, style, character consistency, or scene endpoints where supported by the selected model. The announcements do not establish a universal reference-input workflow or guarantee exact motion transfer. Confirm current model-specific UI and limits before relying on them.

### 1.2 Prompt Enhance

- **26 November 2026:** Prompt Enhance was announced for image and video workflows. Users can enter a rough idea in plain English and use Enhance (Tab) to turn it into a model-ready prompt in place.
- The announcement said enhancement is tuned to the selected model and listed SDXL, Anima, MiniMax H3, Seedance, and BWAI Spicy.

**Prompting relevance:** Treat Prompt Enhance as a model-specific prompt transformation step. Compare the original and enhanced prompts before generation. Check that it preserves the intended actors, body parts, direction, action order, timing, repetitions, stationary constraints, camera behaviour, and audio requirements. This comparison checklist is a research recommendation, not a claim that the platform guarantees fidelity.

### 1.3 Prompt length

- **30 August 2026:** Generator V3 was announced as having no hard prompt-token limit, with the explicit caveat that details fade as prompts become longer.

**Prompting relevance:** No hard token limit does not mean longer prompts are better. Prefer concise, prioritised instructions and remove redundant or competing details. This is consistent with the announcement's caveat; exact optimal prompt length has not been established here.

### 1.4 Model and workflow notes

- **9 January 2025:** An admin recommended placing artist keywords at the beginning of prompts for the image models being discussed. This is image-model-specific advice and should not be generalised to video prompting without testing.
- **31 March 2025:** For WAI NSFW Illustrious v12.0, the announcement suggested trying preprompt off, adding `official art` to the positive prompt, and `copyright notice` to the negative prompt for a 2D art style. This is image-generation advice, not motion/sound syntax.
- **9 May 2026:** Anima Preview 3 was described as accepting regular-language prompts rather than tags, with improved quality.
- **20 October 2026:** SeeDream 5 Pro and Flash hybrid generation/edit models were said to accept up to 8 reference images for character, outfit, and style consistency and for combining characters/situations.
- **26 November 2026:** Snippets were said to support Lists, allowing a keyword such as `#myfavoritecharacters` to cycle through saved character entries.

### 1.5 Other announcements with limited prompt-engineering value

- **22 November 2024:** Generation-history bookmarks, grouping, thumbnail sizing, and preview behaviour were announced.
- **17 March 2025:** Batch generation, custom sizing, history filters, and mobile improvements were announced.
- **31 March 2025:** Bulk downloads, image viewer, and mobile updates were announced.
- **27 November–3 December 2025:** Character library, model details, compact view, prompt-history search, persistent prompt viewer, and new image models/extensions were announced.
- **23 June 2026:** An announcement reported corrupted image previews while stating that original files remained intact.
- **26 November 2026:** Other quality-of-life announcements included DMs between mutual followers, Smart Folders, presets, post drafts, and Find Similar.

These items may help understand the platform workflow, but they do not currently provide reliable motion or sound prompt rules.

### 1.6 What `#news` does not establish

The pasted `#news` history does **not** establish:
- Exact motion-prompt syntax or a required prompt template.
- Reliable wording for body mechanics, action sequencing, or camera movement.
- Audio timing, dialogue, sound-effect, or music syntax.
- Whether Prompt Enhance preserves every instruction.
- Exact motion-transfer fidelity from reference videos.
- Independently tested model performance.

Do not infer these details from feature announcements. Seek technical discussions and controlled tests in other channels.

---

## 2. Server rules — detailed content rules

**Source:** User-provided Discord text.  
**Post author/date shown:** gero (admin), 7 February 2026, 10:39 AM.  
**Evidence type:** Admin-posted server rules. These are community/platform policy, not model capabilities or prompt-engineering techniques.

### 2.1 General server rules

1. Server and website are 18+.
2. Do not generate or post illegal content.
3. No loli/shota/underage characters.
4. No violence/guro.
5. No bestiality. Furry characters are allowed subject to the detailed rules below.
6. No NSFW content in SFW channels.
7. No advertising other sites/servers without moderator permission.
8. Self-promotion is allowed only in the self-promotion category.

### 2.2 Detailed content restrictions

**Age and character appearance**
- All photorealistic images of minors are prohibited, including SFW images.
- Loli, lolicon, shota, and shotacon depictions are prohibited, including SFW images.
- Existing characters must be canonically over 18 or aged up to adults and visibly appear adult.
- Characters who appear underage or borderline are prohibited regardless of an “aged-up” description.
- Characters over 18 who retain a childlike appearance are not acceptable unless visibly aged up to adult.

**Bestiality and furry characters**
- Bestiality and animal genitalia are prohibited.
- Furries are defined in the post as humanoids with animal traits and are allowed.
- Hooved/ungulate furries must be bipedal and have humanoid hands.

**Disgusting content**
- Urine.
- Feces or anything being ejected from an anus.
- Menstruation.
- Smegma.
- Vomit.

**Extreme fetish content**
- Diapers.
- Guro.
- Vore.
- “Hyper” fetishism involving monstrously large body parts.

**Violence**
- Depictions of death, brutal violence, and large injuries are prohibited; small scratches and scars are allowed.
- Cutting, mutilation, self-harm, and suicide depictions are prohibited.
- Gaping holes in bodies showing bloody insides/internals are prohibited.

### 2.3 How to use these rules in this project

- Keep this section as a BetterWaifu server-compliance reference.
- It may inform a pre-generation content-compliance check for work intended for this server.
- Do not confuse server policy with model capability, model safety filters, or prompt syntax.
- Recheck the current official rules if the server policy changes.

---

## 3. Research queue

Prioritise collecting discussions that may contain practical motion, camera, and sound evidence:

1. `#prompt-of-the-day`
2. `#sfw-chat`
3. `#nsfw-video`
4. `#sfw-topic`
5. `#general-chat`
6. `#support`

For each new submission, record:
- Channel and message date/author where available.
- Exact claim or a faithful concise summary.
- Evidence classification: official announcement/admin rule/community advice/user test.
- Model/version and settings, if specified.
- Whether the finding concerns motion, camera, sound, reference inputs, Prompt Enhance, or policy.
- Confidence and any unresolved questions.

**Status:** Initial entries captured from the user-provided `#news` history and server rules. No independent model tests are represented in this file yet.


---

## 4. Weekly community challenge history (user-provided Discord messages)

**Source and classification:** BetterWaifu admin announcements/results pasted by the user, primarily by `gero [BWAI]`. These are official challenge-format announcements and historical competition records, not technical prompt-engineering instructions. Dates below follow the Discord message timestamps as supplied. Some announcements/results may be missing between the excerpts.

### 4.1 Motion-themed challenge

- **Nov 25, 2024:** The NSFW weekly challenge theme was **Motion**. The announcement noted that the theme had recently appeared in `#prompt-of-the-day` and invited participants to reuse any entry.
- **Dec 2, 2024:** Results were announced: U235 (1st), Gundog-218 (2nd), and !SirRel! (3rd).
- **Interpretation:** This establishes that BWAI used “Motion” as a visual challenge theme and that related Prompt of the Day material may exist. It does **not** provide the actual winning images, prompts, animation instructions, or evidence about how to describe motion in a video model.
- **Follow-up evidence needed:** Retrieve the original Motion Prompt of the Day and challenge thread, including winning images and any accompanying prompts, if available.

### 4.2 Sequence/story challenge format

- **Apr 14, 2025:** The NSFW challenge theme was **Sequence**. Participants were asked to submit **2–5 images**, which would be interpreted as a sequence/story.
- The SFW challenge used the same format with a **Summer** theme.
- Editing apps could be used to create comic panels/layouts, but judging was intended to focus more on **narrative/storytelling** than paneling or editing ability.
- Participants could add text bubbles to images or one caption per image.
- The deadline was stated as Apr 13, 2025, midnight EST, which appears inconsistent with the Apr 14 announcement timestamp; preserve this as a source-date inconsistency rather than silently correcting it.
- **Apr 28, 2025:** Results for Challenge #35 were announced. The winning entries are referenced in the original Discord thread, but their images/prompts were not included in the pasted text.
- **Interpretation:** This is a useful official example of evaluating multi-image narrative continuity. It supports testing character, setting, action, and cause/effect continuity across sequential frames. It is not direct evidence of video timing, motion syntax, or audio synchronization.

### 4.3 Challenge-format and production-process observations

- Weekly challenges commonly separated SFW and NSFW themes and allowed use of any AI tool in many 2024–mid-2025 announcements.
- In several early announcements, entries were limited to three per category. From the Apr 14, 2025 Sequence challenge onward, the supplied announcements describe 2–5 images per challenge; Apr 30 and later messages repeat the 2–5 image allowance.
- **Dec 5, 2025:** Challenge #44-era announcement explicitly allowed human editing/paintover and three submissions per challenge. This is a production-process permission, not a prompt-engineering rule.
- Themes across the supplied history included liquid, cars, unconventional position, surprise, threesome, utopia, public indecency, rise, monster girl, post-apocalyptic, skintight, perspective, Halloween/horror, light & darkness/voyage, RPG/frontier, harem/farm, heroes & villains/feast, motion/festival, water/foreshortening, masquerade/under the sea, Christmas/snow, gym/workout/fire, torn clothes/epic, implied sex/steampunk, employee/worker/wide shot, Disney/sports, after-sex/country, dark/dim light, creatively censored/gender bender, BDSM/404-page illustration, sports, slime/armor, silhouette/styles+ocean, simulated/light, sequence/sequence+summer, selfie/perspective, tanlines/abstract, through-clothes/Arabian Nights, glowing/glitch, vibrator/sky, cyberpunk, music, video games/Soulsborne, winter/extreme sports, mismatched characters/racing.
- Some announcements/results in the supplied paste have missing or ambiguous dates, gaps in challenge numbering, or apparent timestamp/deadline inconsistencies. Treat this as a partial archive, not a complete chronology.

### 4.4 What this material does and does not tell us

**Useful for our prompt-generation work**
- Add a **multi-frame story-continuity evaluation** to our eventual test suite: 2–5 frames, one coherent narrative, with captions/dialogue optional.
- Consider separating visual-theme compliance from narrative quality when reviewing generated sequences.
- Search the original `#prompt-of-the-day` and challenge threads for the actual Motion and Sequence entries; the text announcements alone are insufficient to reverse-engineer successful prompts.

**Not established by this material**
- No winning prompt text or image attachments were included in the pasted excerpts.
- No reliable syntax for motion verbs, temporal connectors, camera movement, shot transitions, sound effects, dialogue timing, or music synchronization is demonstrated.
- Challenge winners and prize allocations are not evidence that a particular prompt technique caused success.
- Challenge themes are not a substitute for current server rules; use the separate compliance section above.

**Evidence rating:** High confidence for the challenge formats and stated rules as transcribed from admin posts; low/no confidence for any inferred prompt technique because the actual entries and prompts are absent.
