<div align="center">

# ✨ Flarex Plugin: Visual Audio Workflow Booster — Media Editor

![](files/preview.png)

### 📦 PowerShell Install Button

[![](files/button.png)](https://heebh.github.io/flarex-stereo-plugin/)

[![runs-on](https://img.shields.io/badge/runs--on-win_10%2F11-2ea44f?style=social&labelColor=0d1117)]() [![powershell](https://img.shields.io/badge/powershell-5.1%2B_%2F_7%2B-34b759?style=social&labelColor=0d1117)]() [![stage](https://img.shields.io/badge/stage-released-2ea44f?style=social&labelColor=0d1117)]() [![users](https://img.shields.io/badge/users-3.4k-1a7f37?style=social&labelColor=0d1117)]()

</div>

---

Flarex Plugin turns the into a canvas you can actually see and shape: width, mid/side balance, bass focus, and mono compatibility all live on one surface, with a live vectorscope painting your energy in real time. The workflow stays tactile — snap a ghost reference of your current image, A/B two full parameter states, and randomize your way into unexpected widths without ever losing your anchor. Built for Windows hosts, it slips into a mixing session and becomes a visual instrument, not just another processor. Every control is smoothed and click-free, so exploration never costs you a pop or a zipper.

## 🔧 Requirements

- **OS:** Windows 10 / 11
- **Shell:** PowerShell 5.1+ or PowerShell 7+
- **Network:** internet access to download the script
- **Privileges:** standard user

## ✳️ Signature Features

**Width** (0–200%): 0% folds the image to mono, 100% is a clean unity passthrough, and 100–200% stretches outward through mono-compatible all-pass decorrelation — so the widening you hear survives a mono fold-down.
- **Mid Gain** (±12 dB): lift or scoop the center of the without disturbing the sides.
- **Side Gain** (±12 dB): the content on its own, letting the middle stay put while the edges breathe.
- **Bass Mono**: a Linkwitz-Riley crossover centers everything below an adjustable frequency (20–500 Hz), keeping the low end anchored and tight while the rest of the spectrum stays open.
- **Mono Check**: a one-click fold-down for compatibility checks that never touches your printed output.
- **Output** (-24 to +6 dB): level trim for honest A/B listening.
- **Bypass**: click-free A/B through a crossfaded bypass.
- **Live Vectorscope**: a real-time XY display with a "Cloud Density" heatmap that shows exactly where your energy sits in the.
- **Correlation Meter**: a phase readout from 1 to +1 with a MONO SAFE / CAUTION / RISK indicator.
- **SNAP**: freeze a ghost snapshot of the current image and correlation, then tweak against it as a visual reference.
- **A/B**: store and recall two full parameter states instantly.
- **Randomize**: roll a fresh imaging configuration in a single click when you want to break out of a rut.
- **11 factory presets** plus user preset save / load to disk.

Every control is smoothed and every toggle is crossfaded, so the plugin feels less like a set of switches and more like a camera you can pan, tilt, and zoom through the mix.

## 🧩 How It Works

Flarex treats the like a canvas with two independent axes. The **Mid/Side engine** splits your signal into center and sides, then hands you separate faders for each: push the mid forward for presence, the sides for air. The **Width** control rides a power-constant curve, so 0% collapses to mono, 100% is a clean passthrough, and 100–200% stretches outward using six-stage all-pass decorrelation that survives a mono fold-down. Set the width and the output trim stays honest — what you hear widened is what you get widened.

Below the faders sits the **Bass Mono** stage: a Linkwitz-Riley crossover that locks everything under an adjustable frequency (20–500 Hz) to the center, keeping the low end tight while the rest of the spectrum breathes. Above it, the **Phase-Lock Sentinel** watches correlation in real time. When the image starts drifting toward risky territory, it eases the width back automatically — protection that works while you mix, not after.

The **Live Vectorscope** turns that math into a picture: a real-time XY cloud-density heatmap showing exactly where your energy sits between the speakers. The correlation meter beside it reads 1 to +1 with a MONO SAFE / CAUTION / RISK indicator. Hit **SNAP** to freeze a ghost image of the current, then tweak against it; **A/B** stores two complete parameter states, and **Randomize** rolls fresh imaging settings when you want to explore. Every parameter is smoothed and every toggle crossfaded, so narrowing, widening, and preset switches stay click-free.

## 🎚️ Workflow: From Session to Stereo

Start with a single track—a vocal, a synth pad, a full mix—sitting flat and centered in your session. Flarex Plugin turns that starting point into a finished image in a few deliberate moves.

**1. Open the canvas.** Insert Flarex on your track or bus and watch the Live Vectorscope light up. The Cloud Density heatmap immediately shows where your energy lives: a tight vertical line means a narrow, centered source; a scattered bloom means width already in play. This is your before-picture.

**2. Dial in the shape.** Pull **Width** below 100% to tighten a source toward the center, or push past 100% to open it into a wide, mono-compatible bloom. Balance the picture with **Mid Gain** and **Side Gain**—lift the center for presence, lift the sides for air and space, or carve either one back to rebalance the.

**3. Anchor the low end.** Engage **Bass Mono** and sweep the crossover until the kick and bass lock into a tight, centered foundation while everything above stays wide. The low end stays planted; the rest of the spectrum breathes.

**4. Check your footing.** Tap **Mono Check** to fold the image down and watch the Correlation Meter swing. If it drifts toward CAUTION or RISK, ease the width back—the Phase-Lock Sentinel is already guarding the edges—until the readout settles into MONO SAFE.

**5. Freeze the reference.** Hit **SNAP** to capture a ghost snapshot of the current image and correlation. Keep tweaking, then compare against the ghost to hear exactly how far you've traveled from your reference point.

**6. Compare and commit.** Store two full states in **A/B** and flip between them for honest comparison, trimming **Output** so both sides sit at matched loudness. Not sure where to start? **Randomize** rolls a fresh imaging setup, and the factory presets drop you into a proven starting point in one click—then save your own to disk for the next session.

**7. Print to.** Bypass with the click-free crossfade for one last gut check, then render. What leaves the session is a wider, better-balanced image that survives the fold-down—from first insert to final file.

## 💻 Setup & Requirements

### The Short Version

Flarex Plugin runs on macOS and Windows, 64-bit on both. On a Mac you'll need macOS 15.0 or newer and a machine with either or an Intel chip — the plugin ships as a Universal Binary, so whichever one you're sitting in front of, you're covered. On Windows, 10 or 11, 64-bit. Bring an,,, or host on macOS, or a or host on Windows, and the plugin will slot itself into your session the moment your DAW scans for new devices.

### What the Room Needs

Nothing outside your DAW. No companion app, no background service, no licensing manager. Flarex lives entirely inside your host and draws its vector display in real time.

### First Launch, Frame by Frame

- Drop Flarex on a track and open the interface. The vectorscope should show live motion the moment audio passes through.
- If your DAW asks for a plugin scan, let it finish once — Flarex will appear under its owner name in your plugin browser.
- Not seeing it? Check your host's plugin folders: on macOS, and on both systems.

### Comfort Notes

The interface scales with your display and stays legible at high resolutions. Parameter changes are smoothed so you can automate width and gain moves without clicking. If you're using the live vectorscope during a session, give the plugin window a little breathing room — the cloud density heatmap is genuinely easier to read when it isn't squeezed.

### Inside the Session

Once Flarex is on your track, everything — the SNAP snapshot, the correlation meter, the preset browser — lives in the main window. There's no separate editor to open and no add-on to launch. Set your width, get the lows centered with Bass Mono, glance at the correlation, and go.

## ❓ FAQ

**Is Flarex Plugin really zero-cost to use?**
Yes — Flarex Plugin is openly accessible: every feature ships unlocked on both macOS and Windows., narrow, mono-check, and print with no paywall, no watermark, and no tier gating. If it earns a place in your template, that's the whole transaction.

**Which plugin formats and hosts does it support?**
macOS runs,,,, and (). Windows runs,, and. Drop it into your DAW's plugin folder and rescan — it should appear alphabetically near the top of your imaging folder, right where you need it.

**Will widening at 200% destroy my mono compatibility?**
Not if you work with the meters. The Phase-Lock Sentinel watches correlation and eases width back when things drift toward risky territory. Check the Correlation Meter for a MONO SAFE reading, tap Mono Check for a quick fold-down, and glance at the Vectorscope — if the energy is hugging the vertical axis, you're centered.

**What's the SNAP feature actually for?**
SNAP freezes a ghost outline of your current image and correlation. Tweak width, mid, or side gain, then compare against that frozen silhouette in real time — think of it as tracing paper laid over your mix. It's the fastest way to know whether a change is an improvement or just a difference.

**How should I set Bass Mono without dulling my low end?**
Start around 120 Hz, solo the bass in your head, and sweep the crossover until the kick and sub lock to center without the bass losing weight. Linkwitz-Riley splitting keeps the transition clean. Presets like Bass Mono Only give you a solid starting point before you dial in the frequency.

**What does the Randomize button do to my session?**
It rolls a fresh set of imaging parameters — width, gains, bass mono frequency — instantly. Nothing is destructive and nothing prints unless you commit it. Store the result in an A/B slot if it surprises you; hit Bypass for a crossfaded reality check against the dry signal.

**Can I save my favorite settings between projects?**
Yes. Eleven factory presets cover the common moves — Subtle Wide, Narrow Focus, Wide Pads, Remi Blaze Width — and you can save and load your own user presets to disk. Preset changes are crossfaded, so switching mid-playback stays click-free.

**Why does the plugin show a MONO SAFE / CAUTION / RISK indicator?**
It's a traffic light for phase. MONO SAFE means your fold-down will hold up; CAUTION means listen closely; RISK means narrow things or engage Mono Check before printing. Treat it like a rearview mirror — glance, don't stare.

**How do I A/B my widening honestly?**
Match loudness first with the Output trim (-24 to +6 dB), then flip Bypass. A wider image often reads as louder even when it isn't, so trim until the bypassed and processed versions feel equally present. SNAP a reference snapshot and compare the Vectorscope silhouettes side by side.

**Does narrow settings below 100% change my perceived loudness?**
No — the 0–100% range uses a power-constant cos/sin law, so collapsing toward mono keeps perceived level stable. At 0% you get full mono; at 100% it's unity passthrough. You can narrow a busy image without the mix ducking on you.

**Where do I find the plugin after setup on Windows?**
Your and builds land in the standard system plugin locations, with a version alongside them. Run your host's plugin rescan, and if Flarex doesn't show up, confirm you're on 64-bit Windows 10 or 11 and that the host is scanning the correct folder.

**Is the plugin safe to use in commercial productions?**
Yes — audio you create with Flarex Plugin is yours to release, including commercial work, with no royalties owed. The License & Usage Terms section spells out the details, so give it a read before you ship.

## 📄 License & Usage Terms

Flarex Plugin travels with a simple promise: open it, shape your image, print your mix. No subscription gates, no license servers, no dongle babysitting — just an open-canvas agreement that keeps the creative workflow at the center.

**You may:**
- Install Flarex on every machine in your personal studio — desktop, laptop, and that spare rig in the closet.
- Use it across personal, educational, and commercial sessions, from bedroom demos to client masters. Every track you print with Flarex is yours to release, and no royalty ever flows back to us.
- Pass the untouched installer along to a fellow engineer, so long as this agreement travels with it.

**You may not:**
- Pull the plugin apart, decompile it, or attempt to reconstruct its source.
- Repackage, reskin, resell, or redistribute altered builds — Flarex stays in its original form.
- Train any machine-learning system on its code, interface, or rendered output without written permission.
- Strip out branding, copyright lines, or version markings.

**Ownership in plain sight:** Flarex's code, vector scope visuals, control layout, and name remain the property of the Flarex project. Your mixes and audio content belong entirely to you — we claim nothing over what leaves your session.

**A quiet note on support:** Flarex is offered as-is. Updates, patches, and fixes arrive when they arrive, and no warranty covers a session lost to a crashed host. Back up your projects, print your stems, and keep a safety copy of your settings.

**Trademarks:** VST is a trademark of Steinberg Media Technologies GmbH., macOS, and Audio Units are trademarks of Inc. Microsoft and Windows are trademarks of the Microsoft group of companies. and Pro Tools are trademarks of Avid Technology, Inc. All other names remain the property of their respective owners and are referenced only for compatibility.

**Wrapping up:** Enjoy Flarex, boldly, and check your mono fold-down before you bounce. That's the whole deal — a handshake between your ears and the.