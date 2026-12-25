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


---

## 5. Community feature suggestions and workflow discussions (May–December 2026)

**Source:** User-provided Discord message excerpts. The channel name was not included in the paste, so this is recorded by content rather than guessing a channel.  
**Evidence classification:** Primarily community suggestions, with some admin/helper replies and user-reported experiences. Suggestions are not proof that a feature was implemented unless an admin explicitly confirms implementation.

### 5.1 Directly relevant to prompt construction and character continuity

- **May 6, 2026 — Anima reference-image suggestion:** A user requested reference-image support in Anima prompting to reduce the amount of manual tag prompting. This is a feature request, not confirmation that Anima supports reference images.
- **May 10, 2026 — reference-pose and reference-face suggestion:** A user asked for more specialised reference controls, specifically pose and face references. No implementation confirmation appears in the supplied excerpt.
- **May 24, 2026 — tag discovery and autocomplete:** Users requested a searchable tag overview organised by categories (for example, face/emotion or demi-human), a larger autocomplete suggestion limit than 30, and alphabetical sorting as an alternative to popularity-based sorting. These are image/tag workflow requests, not motion syntax.
- **Nov 11, 2026 — multiple-character prompting:** A user requested separate prompt areas for a second character in the same image. This identifies a practical weakness in single-prompt character separation, but does not establish that separate prompt fields exist.
- **Nov 18, 2026 — negative-prompt snippets:** A user proposed attaching a negative-prompt snippet to a normal snippet so that using the positive character/feature snippet automatically injects its associated exclusions. The example was constraining a dragon's horn style when image-reference support is unavailable. This is a useful design concept for reusable prompt modules, but it remains a suggestion in this excerpt.
- **Dec 7, 2026 — helper advice for OC consistency:** A helper suggested putting the complete original-character description into a saved snippet, then prompting only the action the character should perform. The helper said this should theoretically avoid having to describe the OC again each time. This is community/helper advice, not a controlled consistency test.
- **Nov 2–3, 2026 — character/model mismatch:** A user reported a character generating with incorrect ears despite using a model character prompt. A helper explained that character lists are controlled by model creators and may be stale; they suggested trying other model variants, restoring the franchise name in the prompt, and using a character sheet as a reference image with SeeDream. An admin separately said newer Anima models seemed better at artist tags in their own experience. These are model- and character-specific community observations, not universal rules.
- **Nov 9–10, 2026 — SeeDream reference ordering:** Users requested a recently-used reference-image list and the ability to drag reference images to change their order/number. This indicates that reference order and selection workflow matter to users, but the excerpt does not prove that changing order changes model weighting or output.
- **Dec 6, 2026 — character-sheet workflow suggestion:** A helper suggested asking another AI to produce a natural-language character description from a character image, then using Anima to recreate it; alternatively, create a character sheet with SeeDream and use that sheet as a reference image. Treat this as an unverified workflow idea requiring controlled comparison.

**Prompt-system implications to investigate later**
1. Support reusable character identity blocks/snippets separately from per-shot action instructions.
2. Consider optional paired positive/negative snippet modules for recurring character or anatomy constraints.
3. For multi-character scenes, explicitly label each subject and bind each action to the correct subject; investigate whether the platform offers per-character prompt fields.
4. Treat reference-image order, role (face/pose/identity/style), and character-sheet usage as separate test variables. Do not assume they have distinct model-side semantics unless tested.
5. Keep model-specific character-library freshness separate from prompt quality: an inaccurate base character entry may require explicit corrective description or a different model.

### 5.2 Video and motion-related user observations

- **May 11, 2026 — video history thumbnails:** A user requested displaying a representative frame from each generated video in private statistics/history to make videos easier to identify. This is a library/UI request, not a generation technique.
- **Nov 12, 2026 — BWAI Spicy video cost:** A user liked Spicy videos but considered them expensive and suggested a lower-quality, cheaper mini version. This is pricing/product feedback, not evidence about video quality or prompt performance.
- **Nov 15–16, 2026 — comic continuity question:** A user asked how to maintain continuity in a BWAI comic. A moderator redirected them to a more relevant prompt-craft channel, but no actual continuity answer was included. This is a lead for further channel research, not a resolved technique.
- **Nov 15–16, 2026 — Seedance vs MiniMax comment:** A user said MiniMax made many face errors during motion and cost more, while Seedance 1.5 had been good for simple animation without face morphing; they also said MiniMax followed instructions well. This is a single user's subjective comparison with no clips, prompts, settings, or repeat tests. Record as a hypothesis to test, not a model ranking.
- **Dec 20, 2026 — MiniMax H3 duration request:** A user asked whether the maximum video duration could be extended to 30 seconds. This is a feature request and does not confirm current or future duration limits.
- **Dec 18, 2026 — video challenge previews:** A user requested a video indicator on challenge preview cards so video entries are distinguishable from still images. This is UI feedback only.

**Motion-research implications**
- Face identity stability during motion is a specific evaluation dimension worth adding to model comparisons (alongside instruction adherence, motion naturalness, and temporal consistency).
- Simple animation and complex action should be tested separately; one user's report is not enough to conclude that a model is better for either.
- Comic/story continuity needs dedicated research from the prompt-craft channel; the current excerpt contains the question but not the answer.

### 5.3 Prompt workflow, iteration, and asset organisation

- **May 14, 2026 — remix discovery:** Users discussed the visibility of the Remix control on Explore thumbnails. This may help discover reusable community prompts where remixing is enabled, but does not establish prompt quality or whether the original prompt is complete.
- **May 2026 — bookmarks and saved posts:** Users requested a separate save/bookmark function for other users' posts, distinct from likes, to retain useful examples without using likes as personal bookmarks. Later messages again requested easier access to saved examples.
- **Oct 29–30, 2026 — mobile settings friction:** A user described the many taps needed to reach settings and adjust custom aspect ratios on mobile. An admin then confirmed adding an unassigned-folder option, quick delete from the create-page context menu, and aspect-ratio selection directly on the mobile create bar.
- **Nov 9, 2026 — snippet edit history:** A user requested version history for snippets, limited to the latest 10 edits, to make prompt experimentation reversible without external version tracking. No implementation confirmation appears in this excerpt.
- **Nov 29–Dec 1, 2026 — global and local folder assignment:** A detailed discussion proposed keeping global auto-add folders while also allowing per-generation folder selection, with recreated images inheriting their original folder(s). One suggested combining global and local selections by union. This is an asset-management workflow proposal, not prompt syntax.
- **Dec 13, 2026 — custom folder ordering and bookmarks:** A user reported that auto-added images appeared at the bottom of a custom-sorted folder and requested a second bookmark type and custom bookmark colours. This may affect how prompt iterations and preferred outputs are tracked.
- **Dec 6, 2026 — MCP folder operations:** A user proposed folder-aware MCP tools for listing, creating, modifying, and adding/removing images from folders, plus folder selection in image/video generation and folder-filtered image listing. This is a user feature request, not confirmation of current MCP capabilities.
- **Nov 21, 2026 — post-generation text:** A user requested adding text and speech bubbles after image generation because some models do not handle text well. This may be relevant to comic production workflow, but it is not a video dialogue or audio-generation technique.

### 5.4 Platform capacity, queue fairness, and unrelated product feedback

- **May 5–7, 2026 — bulk generation limits:** Users and moderators discussed limiting simultaneous generation to protect queue fairness, including the effect of very large numbers of concurrent tabs/jobs on other users. A helper explained that the queue is a mix of model queues and users. This is operational context; it does not imply that opening multiple tabs improves throughput.
- Other discussions covered payment methods, daily rewards, notifications, moderation flags, profile covers, artist search, content filters, folder management, avatar rings, and general UI issues. These do not contribute directly to motion/sound prompt engineering and are not expanded here.
- **Dec 3, 2026 — regional payment and reward differences:** Users reported payment/reward availability varying by region. This is product-access feedback only.

### 5.5 Evidence boundaries and follow-up

**Stronger evidence in this excerpt**
- Admin confirmation that certain mobile create-page and folder-management UI changes were added (Oct 30, 2026).
- Helper's explicit snippet suggestion for preserving an OC description while changing only the action (Dec 7, 2026), classified as practical advice but not experimentally validated.
- Multiple users independently raised needs around reference-pose/face control, multi-character prompting, and reference-image ordering. This demonstrates recurring workflow pain points, not the effectiveness of a particular solution.

**Unverified hypotheses to test**
- Whether reusable character snippets measurably improve identity consistency across different actions/scenes.
- Whether face/pose/character-sheet references produce distinct benefits and whether their order matters.
- Whether MiniMax H3 is more instruction-faithful but less stable in facial identity than Seedance for comparable prompts/settings.
- Whether separating each character's description/action into dedicated prompt fields improves subject-action binding.
- Whether negative-prompt snippets reduce recurring anatomy/style errors without suppressing desired details.

**Do not adopt as established rules**
- Do not claim Anima reference-pose or reference-face controls are available based on the May suggestions.
- Do not claim a feature request was implemented unless an admin explicitly confirms it or the current UI is checked.
- Do not rank video models from the single Seedance/MiniMax anecdote.
- Do not infer that reference-image ordering changes model attention or weighting.

**Evidence rating:** Moderate confidence for the existence and wording of the community requests as transcribed; low confidence for performance claims and proposed prompting workflows because no paired prompts, settings, outputs, or repeat tests were supplied.
