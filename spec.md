# Spec: The Alternative Desktop Synthesizer Garden

## Overview

A single-page, self-contained HTML landing page for a project that creates desktop-native synthesizer instruments. The page uses a Mediterranean garden metaphor to present a collection of experimental musical instruments built for personal computers. The tone is casual, slightly self-deprecating, and conversational — mixing poetic garden imagery with offhand asides ("kind of nifty, at best", "Pizza rolls are often times present", "It is indeed go time, broski").

## Project Structure

```
thealternativedesktopsynthesizergarden/
  index.html          # Single-file application (HTML + CSS + JS)
  a_A_beautiful_garden_a.jpeg   # Hero image (1920px, optimized)
  b_A_beautiful_garden_a.jpeg   # Philosophy section illustration and footer image
  flux-2-pro_a_A_beautiful_garden_a.jpeg   # CTA section image
  cta-garden-small.jpg          # CTA section small image between buttons
  og-image.jpg                  # 1200x630 social share image (Open Graph / Twitter)
  recraft-v4_b_A_beautiful_garden_a.png    # Full-res source for cta-garden-small.jpg (not referenced by the page)
  qwerty screenshot.png   # QWERTY Tempered instrument card screenshot
  windows screenshot.png  # Window Candy instrument card screenshot
  labyrinth screenshot.png # Labyrinth instrument card screenshot
  equal justice screenshot.png # Equal Justice instrument card screenshot
  hailstone harmonics screenshot.png # Hailstone Harmonics instrument card screenshot
  Poly Molly Screenshot.png    # Poly Molly instrument card screenshot
  crosshatch screenshot.png    # Crosshatch instrument card screenshot
  peer pressure screenshot.png # Peer Pressure instrument card screenshot
  volunteers screenshot.png    # Volunteers instrument card screenshot
  ownwake screenshot.png       # Ownwake instrument card screenshot
  critical band screenshot.png # Critical Band instrument card screenshot
  solid solution screenshot.png # Solid Solution instrument card screenshot
  spec.md             # This file
  README.md           # Project readme
```

Below-the-fold images use `loading="lazy"` and `decoding="async"`; instrument screenshots carry explicit `width`/`height` attributes (with CSS `height: auto`) to reserve layout space. The head includes SEO meta tags, Open Graph/Twitter cards pointing at `og-image.jpg`, JSON-LD structured data, and an inline SVG seedling favicon.

## Technical Stack

- **HTML5** - Single document, no external dependencies (except Google Fonts)
- **CSS** - Embedded styles with CSS custom properties, animations, gradients, and responsive breakpoints
- **JavaScript** - Vanilla JS for procedural element generation, IntersectionObserver animations, and Web Audio API synthesis
- **SVG** - Inline SVG for the vine divider in the Vision section
- **Images** - JPEG/PNG files for hero, illustrations, instrument screenshots, and CTA section
- **Fonts** - Cormorant Garamond and EB Garamond via Google Fonts

## Page Sections

### 1. Hero
- Full-viewport landing section (`min-height: 100vh`)
- Title structure:
  - "The Alternative Desktop" (small, uppercase, muted)
  - "Synthesizer" (main word)
  - "Garden" (italic, gold-light color)
- Subtitle: "We make synths that are kind of nifty, at best. They don't work well on mobile. Some work with midi. Get off your dang phone."
- Background: sky gradient from deep purple (#1a0a2e) through mid purple (#3d1c56), warm burgundy (#8b3a4f), gold (#d4856a), light gold (#eaa845), back through gold/warm to sky-dark and sky-black at the bottom
- Procedurally generated stars (80) with randomized positions, sizes, durations, and opacities
- Procedurally generated fireflies (20) with randomized paths and timing
- Hero image: `a_A_beautiful_garden_a.jpeg` with mask gradient and 0.8 opacity
- Two gold ornament lines (above and below title) with pulsing glow animation
- Scroll indicator at bottom:
  - "Enter" button that smooth-scrolls to the philosophy section and triggers the ambient hum
  - Three gold arrows in a row below the button
  - Entire indicator has a bobbing animation

### 2. Philosophy ("A Garden Grows")
- Two-column layout: philosophy text + garden illustration
- Garden illustration: `b_A_beautiful_garden_a.jpeg` with radial mask and drop-shadow, scales on hover (1.5s transition)
- Drop cap on first paragraph (gold, 4rem Cormorant Garamond)
- Text content:
  - Paragraph 1: "Every great synthesizer begins as a seed. Or a weed. I failed school, so I cannot confirm. It is a quiet idea planted in the soil of curiosity, watered by late nights and a computer fan that sounds like a jet engine. Pizza rolls are often times present. Here, we tend to those seeds with care and also fear."
  - Paragraph 2: "This garden is a collection of desktop instruments, each one native to the machine it lives on. They are not emulations of hardware past. They are mutilations of hardware past. They are tools grown from whatever the personal computer itself has to offer, which is usually weird and always running too many tabs."
  - Paragraph 3 (purple-paragraph class, dark purple with hover effect): "We build for the future of music. For the producer at 2 AM. For the producer at 3 AM who forgot to eat. For the producer at 3:30 AM whose reverb sounds incredible but whose life is a disaster. For anyone who believes the desktop is not a limitation, it is a landscape. Put plants in it. This is all very serious."
- Fade-in on scroll via IntersectionObserver
- Text paragraphs lighten on hover
- Background gradient transitions from sky-black to sky-light

### 3. Instruments ("Behold, the Fruits of our Labor")
- Twelve instrument cards in a grid, each linking to its subdomain:

| Card | Name | Subdomain | Description | Tag |
|------|------|-----------|-------------|-----|
| 1 | QWERTY Tempered | qwertytempered.thealternativedesktopsynthesizer.garden | An equal-tempered instrument born from the keys beneath your fingers. The keyboard becomes a keyboard. May we frighten you? | Experimental Tuning |
| 2 | Window Candy | windowcandy.thealternativedesktopsynthesizer.garden | A love letter to an era when the desktop was a frontier. Nostalgia rendered as sound, dial-up tones turned to drones. Is it practical? That's for me to know and for you to know too, unless you don't want to. idk | Canned Nostalgia |
| 3 | Labyrinth | labyrinth.thealternativedesktopsynthesizer.garden | An instrument that tends itself. Knobs turn without your touch, parameters drift like wind through olive branches. Surrender control. Try playing some notes and hitting the wild button frantically for a different, less pleasant approach. | Autonomous Synth |
| 4 | Equal Justice | equaljustice.thealternativedesktopsynthesizer.garden | One note to rule them all, and in the equal temperament bind them. One ground note, locked in perfect (well, equal) temperament, while every overtone floats above in pure just intonation. It's like building a church on a parking lot. Beautiful above, asphalt below. Does it sound incredible? Only if you don't think too hard about the foundation. | Hybrid Tuning |
| 5 | Hailstone Harmonics | hailstoneharmonics.thealternativedesktopsynthesizer.garden | The Collatz conjecture, played as music. Halve an even number and the melody falls; triple an odd one and add one, and it leaps. Every number ever tested comes home to 1, the tonic, and nobody in nearly ninety years has managed to prove why. We couldn't either, but we did make it sound pretty. Hail is bad for gardens. | Sonified Math |
| 6 | Poly Molly | polymolly.thealternativedesktopsynthesizer.garden | A polyrhythmic synthesized drum machine that plays in more time signatures than you can count on both hands. And maybe some feet. Set your ratios, hit start, and try not to think about the existential implications of a hi-hat existing in 7/4 while the kick is in 4/4. Your brain will adjust. Probably. | Polyrhythmic Drums |
| 7 | Crosshatch | crosshatch.thealternativedesktopsynthesizer.garden | A whole studio, for when one strange instrument isn't enough. Every track gets its own tuning and every lane its own meter, with synths from vintage analog to bowed strings and spectral clouds. Write nu-disco in 7/4 in Equal Justice's tuning, then export MIDI that keeps every microtonal bend. Twelve-tone pop works too, if you insist. Every garden needs a greenhouse. | Microtonal Studio |
| 8 | Peer Pressure | peerpressure.thealternativedesktopsynthesizer.garden | A drum machine with no clock. Each voice is a population of coupled oscillators with its own idea of the tempo, and the beat is the consensus they reach. Raise the pressure and they lock into a groove; lower it and they drift apart. Offbeat voices find the backbeat on their own. Tap a tempo and they follow it, then slowly forget. Anchors hold a tempo nothing can move. | Clockless Drums |
| 9 | Volunteers | volunteers.thealternativedesktopsynthesizer.garden | A heterophony synth. You play a tune and a group of voices plays along, each with its own timing and ornaments: one slides up into each note, one sings an octave down and half a beat behind, one whistles grace notes and trills, one plucks. Hold a note and a chord forms from its overtones. Pause and they sing your phrase back. Play it from a MIDI keyboard or the computer keyboard, in 53 modes and scales. | Heterophony Synth |
| 10 | Ownwake | ownwake.thealternativedesktopsynthesizer.garden | We dug a pond and it started making noise. Every note is a droplet running in circles, knocked around by waves it made itself. Relatable. The pads play chords that slosh politely into each other, and you can drag across the water to sing over them like a haunted canoe. Turn up Memory and the pond remembers everything you've ever played and brings it up at dinner. Is it relaxing? Until about 40%, yes. No lifeguard on duty. | Droplet Synth |
| 11 | Critical Band | criticalband.thealternativedesktopsynthesizer.garden | A lead synth designed around your ears instead of asking them nicely. Hearing sorts sound into about forty bands, and two overtones crowding one band is where buzz comes from. So every note gets one overtone per band. Bright, no buzz. Hold a note and its octave, fifth, third and ninth wander off one at a time to their own spots between the speakers, until one finger is playing a chord. Lazy? Efficient. It only plays one note at a time, but it makes that note everyone's problem. | Psychoacoustic Lead |
| 12 | Solid Solution | solidsolution.thealternativedesktopsynthesizer.garden | A pad and arpeggio synth with a chemistry set. Pick a substance: Epsom salt, urea, a few sulfates you last met in tenth grade. The measured spacings between the layers of its crystal become extra notes above the ones you play, so every chemical has its own harmony and none of them asked permission. Cool it and more of the overtones crystallize into still tones. Warm it and they dissolve and wander: all of them in urea, some in Epsom salt, none in lithium sulfate. Sodium sulfate changes crystal at 32 °C and trades its minor third for a major one, which is more character development than most synths get. Do not taste the instrument. | Chemistry Synth |

- Each card has a full-width screenshot with triple-layered flamboyant border (inner gold gradient, dark outer frame, outermost gold gradient)
- Screenshots at 55% opacity by default, fully opaque on hover
- Three columns on wide screens (one below 900px); cards left over in the last row are centred (one alone in the middle column, two shifted half a column in)
- Hover effects: lift (-8px), gold border glow, radial gradient overlay, gold top-line reveal, heading color change, paragraph text shifts to gold-light with 2px lift
- Background gradient transitioning from sky-light to transparent

### 4. Vision
- Centered layout
- Bridge text: "These are not static tools. They are living instruments, meant to evolve with you. It is indeed go time, broski. Grab a light beer and do your thang miss twang."
- Vine divider SVG with lavender and jasmine flowers, leaves, and curving stems
- Quote: "We do not build synthesizers to recreate the past. We grow synthesizers to recreate the present."
  - Gold decorative lines on left/right that expand on hover
- Supporting text: "Each instrument in this garden is free to use, free to modify, and free to inspire. The desktop is our soil. Water is our liquid. Sound is what blooms."

### 5. Call to Action
- Flux image at top with slow hover scale (1.5s)
- "Step inside and see what has taken root." text (gold, italic Cormorant Garamond)
- Gold ornament divider
- Button row: "Explore the Garden" link → small garden image (`cta-garden-small.jpg`) → "Don't Explore the Garden" button
- "Explore the Garden" links to `#instruments` and triggers a plink sound
- Terracotta-to-gold gradient background on buttons
- Hover effects: ripple expansion, gradient shift to gold/terracotta, box-shadow glow, slight lift

### 6. Footer
- Background image: `b_A_beautiful_garden_a.jpeg` with mask gradient and 0.15 opacity
- Gold gradient overlay from bottom
- Gold ornament line
- Copyright: "The Alternative Desktop Synthesizer Garden - 2026"
- "MADE BY JASONB" link to stacker.news/jasonb (plays plink on click)
- Footer text lightens to gold on hover

## Visual Design

### Color Palette
- **Sky**: sky-black (#0d031a), sky-dark (#240b36), sky-deep (#1a0a2e), sky-mid (#3d1c56), sky-warm (#8b3a4f), sky-gold (#d4856a), sky-light (#eaa845)
- **Earth tones**: stone (#c4a882), stone dark (#8b7355), terracotta (#c67b5c), terracotta dark (#a05a3c)
- **Florals**: lavender light (#c4b5d0)
- **Accents**: gold (#d4a853), gold light (#f0d48a), cream (#f5efe6)
- **Text**: light (#f0e6d6), muted (#c4b5a0)

### Animations
- **Twinkle** - star opacity oscillation (0.2 to variable max, 2-6s duration)
- **Float** - firefly movement with CSS custom properties for dx/dy (6-14s duration)
- **Ornament glow** - brightness pulsing on decorative gold lines (4s cycle)
- **Bob** - scroll indicator vertical oscillation (2s cycle, 8px displacement)
- **Fade-in** - elements appear on scroll via IntersectionObserver (threshold: 0.1)
- **Card hover** - lift, glow, and color transitions with cubic-bezier easing
- **Text hover** - paragraphs and titles lighten on hover
- **Vine divider hover** - opacity increase and slight scale
- **CTA button hover** - ripple expansion, gradient shift, box-shadow glow
- **Image hover** - slow 1.5s scale and filter transitions
- **Reduced motion** - `prefers-reduced-motion: reduce` disables the chaos screen shake and color flash, firefly movement, and the scroll-indicator bob

### Responsive Breakpoints
- 1200px - reduced gaps (3rem/2rem), garden illustration height 500px, philosophy text light
- 900px - single-column philosophy, garden illustration moves above text (order: -1), single-column instruments (max-width 400px), hero image height 50%
- 600px - reduced padding (4rem/1.5rem), hero padding 1.5rem, hero subtitle 1rem, scroll indicator bottom 2rem, philosophy padding-top 6rem, garden illustration 350px, instrument card padding reduced, CTA padding 5rem/1.5rem, CTA illustration 250px, button 0.8rem/2rem at 1rem font, footer padding 5rem/1rem/2rem
- 400px - hero h1 2rem, section title 1.6rem, garden illustration 280px, reduced chaos shake (no rotation, smaller translations)

## Audio Features

### Ambient Hum
- Triggered on first user interaction (Enter button or any click)
- **14-voice Cmaj9#11 chord** spread across 4+ octaves:
  - C1 sub (32.70 Hz, sine) × 3 detuned voices
  - C2 (65.41 Hz, triangle)
  - E3 (164.81 Hz, sawtooth)
  - B3 (246.94 Hz, sawtooth)
  - F#4 (369.99 Hz, sawtooth)
  - A4 (440.00 Hz, sawtooth)
  - D5 (587.33 Hz, triangle)
  - G5 (783.99 Hz, sine)
  - C#6 (1108.73 Hz, sine)
  - E6 (1321.00 Hz, sine)
  - G#6 (1663.00 Hz, sine)
  - B7 (1975.53 Hz, sine)
- **Staggered entry** — each note fades in 1.2s after the previous, with 5-9 second individual ramps (~18 second total bloom)
- **Pitch glide** — all voices modulated by a 0.03Hz LFO (±6.2 semitones, ~33s cycle)
- **Per-voice LFOs** — volume modulation (0.015-0.055Hz) and detune modulation (0.01-0.04Hz)
- **4 filter sweeps** at different speeds:
  - Lowpass at 1200Hz (0.008-0.02Hz)
  - Bandpass at 700Hz (0.004-0.012Hz)
  - Highpass at 100Hz (0.02-0.04Hz)
  - Bandpass at 400Hz (0.015-0.025Hz)
- **Stereo panning** on higher notes (A4+) with independent LFOs
- **Tape saturation** via tanh waveshaper
- **Chorus** with modulated delay and breathing mix
- **7-second convolution reverb** with synthetic impulse response
- **Delay** with feedback loop feeding into reverb

### Plink Sound
- Triggered on "Enter" button and "Explore the Garden" link
- **4 notes** (C#6, E6, G#6, B7) staggered 40ms apart with 1.5s decay
- **Echo delay** — 300ms left, 380ms right with lowpass filter, panning LFO, and 0.5 feedback
- **8-second convolution reverb** for cosmic space

### "Don't Explore the Garden" Chaos
- **Screen shake** — 20 iterations of violent translation + rotation (reduced on mobile)
- **Color flash** — rapid hue rotation, saturation spikes, and inversion on the sky gradient
- **Horrible noise** — 3-second stereo buffer with:
  - 10 detuned oscillators with LFO frequency modulation
  - 3 FM synthesis voices with aggressive carrier modulation
  - 3 ring modulation pairs
  - 3 noise layers
  - Click trains, siren sweeps, drill sounds
  - 5 sub-bass oscillators (18-35 Hz)
  - 3 rumble layers (32-50 Hz)
  - Low growl with FM modulation
  - Heavy waveshaper distortion (k=200)
  - Dynamics compressor

## Key Design Decisions

- **Single file** - HTML, CSS, and JS all in one file for portability and zero build step
- **External images** - uses JPEG/PNG files for visual richness (hero, illustrations, instrument screenshots, CTA section)
- **No frameworks** - vanilla HTML/CSS/JS only
- **Garden metaphor** - consistent visual language throughout (plants, vines, earth tones, gold accents)
- **Desktop-native philosophy** - instruments are designed for the personal computer, not emulations of hardware
- **Conversational tone** - text mixes poetic imagery with casual, self-deprecating humor and asides
- **Subdomain architecture** - each instrument lives on its own subdomain of thealternativedesktopsynthesizer.garden
- **Audio-first experience** - ambient hum, plink sounds, and chaos audio are core to the experience
