write a post for contra stitch challenge.





Your submission must include:

Link to your project or prototype

Short written description of what you built

Screenshots or screen recording of the experience

Brief explanation of how you used Stitch(features like code exports,  In-place AI edits using prompts and point-and-click interactions, Native motion, animation, shaders, and hover states on HTML canvas)

Feedback on your experience using the platform.





explain in brief what rabbit hole is.





my workflow below



build core fucntioanlity and prod ready app without UI focus



after building rework frontend UI design with stitch



build design.md with stitch

pika.art but light mode





Used the design.md to build prompts and create UI screens from stitch

Ui screen, edits in place, added motion/animation

export code to opencode

features used of stitch - entry exit animation , skelton aniamtions, content loading aniamtions, page load animations, key interaction animations, ai edit in place, animation feature, design.md generation.

final changes in opencode and bug smashing.







stitch link - https://stitch.withgoogle.com/projects/8481236049915644274



live link - https://rabbitholeweb.netlify.app/



GitHub -https://github.com/sushobhanparida/rabbit-hole













Prompts used:



HOME



Anatomy: Mobile app home screen. Top: app title "Rabbit Hole" with user avatar. Below: search bar with placeholder "What do you want to learn today?" and 3 topic pills (JetBrains Mono caps). Section "My Collection" — horizontal scroll of glass cards (frosted white, backdrop-blur, 24px radius). Section "Community" — vertical list of topics with vote buttons. Fixed bottom tab bar with Home + Leaderboard.



Vibe: Luminous Motion design system — warm off-white canvas (#fbf9f6). Cards use glassmorphism: frosted white with blur, soft elevation instead of shadows. Subtle lavender (#CFC3FF) for active states and search focus glow. Warm apricot (#FFD184) for progress indicators. Deep onyx (#0D0D0D) text. Bricolage Grotesque 700 for card titles. Hanken Grotesk 400 for body. JetBrains Mono 500 caps (12px) for metadata labels and pills. 24px radius on cards, 9999px on pills, 8px on small elements. Lavender→pink gradient on interactive elements. Generous 32px+ gaps between sections. 8px spacing base unit.



Content: "Rabbit Hole" as app name. Cards: "Why Concorde Failed", "The Fermi Paradox", "How GPS Works".



Motion: Pika's spring overshoot (0.34, 1.56, 0.64, 1). Tab switch spring-slide 0.3s. Cards stagger entrance with bounce. Search focus: lavender glow. Bottom nav active: lavender gradient transition. Glass cards subtle lift on hover.



Topic

Anatomy: Mobile topic detail page. Full-width hero image (16:9, lavender gradient overlay #CFC3FF→transparent). Title overlaid in Bricolage Grotesque 800. Scrollable content on warm off-white (#fbf9f6). Description in Hanken Grotesk 16px. Metadata row: JetBrains Mono caps for "12 MIN", "34 CARDS", author avatar. Two buttons: "Save" (outline, lavender border, 8px radius) and "Start Learning" (lavender→pink gradient fill, 8px radius, bounce on hover). Bottom tab bar.



Vibe: Luminous Motion + editorial. Hero image has glass-like frosted overlay. Metadata feels like a tech spec sheet (mono caps). CTA feels magical (gradient + bounce). 24px corners on image container. Warm apricot accent on the start button as secondary highlight.



Content: Title "Why Concorde Failed" with Concorde jet image. "A look at the supersonic dream that couldn't sustain itself."



Motion: Hero slow reveal (1.05→1 scale, 0.6s spring overshoot). Metadata JetBrains caps spring-stagger with bounce. Start button spring scale 0.9→1 with lavender glow.





Card DECK

Anatomy: Full-screen card deck — fixed, no page scroll. Thin progress bar at top with lavender→apricot shimmer gradient. Card fills viewport with inner scroll. Card is glassmorphism — frosted white with blur, 24px radius, soft elevation. Category label in JetBrains Mono caps 11px (#CFC3FF lavender). Title in Bricolage Grotesque 700. Body in Hanken Grotesk 16px. Bottom: narration (headphones), bookmark, share — 2px icons. Quiz cards: question in Bricolage Grotesque, 4 answers as glass tiles (frosted, 16px radius, selected = lavender tint). Navigation dots at bottom. Background uses subtle lavender→warm off-white gradient.



Vibe: Luminous Motion reading experience — cards feel like floating frosted glass panels. The lavender accent signifies "AI-generated wisdom." The apricot progress bar is the only warm element, guiding you forward. Textured minimalism through glassmorphism rather than flat colors.



Content: Hook: "In 2003, a simple email changed everything about how we understand the universe." Fact: "Concorde flew at 1,354 mph — twice the speed of sound — but only 14 ever entered service." Quiz: "Why was Concorde retired?" Options with glass tile styling.



Motion: Card transition: spring overshoot (0.34, 1.56, 0.64, 1). Exit scale 1→0.95 + opacity fade. Next card bounces in from right with glass shimmer reveal. Progress bar: lavender→apricot animated shimmer. Quiz options: spring-stagger with overshoot. Narration pulse: lavender glow ring (scale 1→1.6, opacity 0.4→0). Next card peeks from behind with reduced scale + frosted blur.



Completion

Anatomy: Mobile completion screen. Centered layout. Warm off-white (#fbf9f6). Large award icon (line art, 2px) in lavender. Score "85%" in Bricolage Grotesque 800 (#0D0D0D). "Learning Complete" in Bricolage Grotesque 700. XP breakdown: glass rows (frosted, 16px radius, subtle lavender tint on bonus rows). Each row has JetBrains Mono caps label + value. Toggle "Save to Collection" — glass track with lavender knob. "Connect to" row: small glass cards (24px radius) with JetBrains Mono caps relationship badge ("DEEPER", "BROADER", "RELATED"). Two buttons: "Back to Home" (lavender→pink gradient) and "Restart" (outline, 1px lavender border).



Vibe: Completion as a reward screen — glass cards feel like achievement panels. Lavender accents throughout. Apricot on the XP bonus rows for warmth. The frosted glass treatment makes the data feel substantial yet airy.



Content: 85%, 3/3 quiz, 12 cards, +15 streak, +50 completion, 185 XP. Connected: "The Supersonic Legacy" (DEEPER), "Aviation Economics" (BROADER), "The Concorde's Competitors" (RELATED).



Motion: Award icon spring 0→1 (Pika overshoot). Score count-up 0→85 (0.8s). XP rows spring-stagger from bottom like cards being dealt. Progress bar: lavender→apricot shimmer while filling. Connected cards spring-enter with stagger. Glass panels fade-in with blur reveal transition.

