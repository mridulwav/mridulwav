![mridulwav — Yoru on a CRT, a cassette player and the lights of Shimla](./mridulwav.png)

<p align="center">
  <strong>午前二時、まだ起きてる？</strong><br>
  <samp>2 AM IN SHIMLA &nbsp; ✦ &nbsp; STILL AWAKE?</samp>
</p>

# Hey, I’m Mridul Sharma

Some nights I’m building an anime player in React. Other nights I’m writing x86 assembly just to get a computer to say hello.

I’m finishing my BCA at **Himachal Pradesh University** in Shimla. I’ve worked on Flutter apps and Node.js services as a software development intern at **Fusion Cards**.

## 深夜放送　Midnight radio

<p align="center">
  <a href="https://radiohead.bandcamp.com/music"><img src="./assets/radio/shimla-fm.svg" width="98%" alt="Shimla FM · Radiohead on Bandcamp"></a><br>
  <a href="https://open.spotify.com/track/73CKjW3vsUXRpy3NnX4H7F"><img src="./assets/radio/the-bends.svg" width="32%" alt="Play Fake Plastic Trees from The Bends by Radiohead on Spotify"></a>
  <a href="https://open.spotify.com/track/63OQupATfueTdZMWTxW03A"><img src="./assets/radio/ok-computer.svg" width="32%" alt="Play Karma Police from OK Computer by Radiohead on Spotify"></a>
  <a href="https://open.spotify.com/track/4wajJ1o7jWIg62YqpkHC7S"><img src="./assets/radio/in-rainbows.svg" width="32%" alt="Play Weird Fishes / Arpeggi from In Rainbows by Radiohead on Spotify"></a>
</p>

<p align="center">
  <samp>ただ、音楽を。 &nbsp; ✦ &nbsp; Records open Spotify · The tuner opens Bandcamp · <a href="./assets/radio/README.md">Liner notes</a></samp>
</p>

I named my Flutter music player **Tsuki (月)**. If this page had a soundtrack, it’d be these three songs mixed with the music from [*PiCNiC*](https://iwaifilm30th.com/archives/lineup/picnic) and [*Beach Boys* · ビーチボーイズ](https://fod.fujitv.co.jp/title/4314/).

## 作品集　Selected projects

<p align="center">
  <a href="https://github.com/mridulwav/yoruwav"><img src="./assets/yoruwav.webp" width="32%" alt="Yoruwav — Yoru the headphone cat with a stack of anime tapes"></a>
  <a href="https://github.com/mridulwav/CoolAf"><img src="./assets/coolaf.webp" width="32%" alt="CoolAf — a glowing terminal and a sleeping cat"></a>
  <a href="https://github.com/mridulwav/UCBS-Attendance-app"><img src="./assets/ucbs.webp" width="32%" alt="UCBS Attendance — a phone and a classroom register"></a>
</p>

**[01 · Yoruwav](https://github.com/mridulwav/yoruwav)** &nbsp; `React` `TypeScript` `Fastify` `Supabase`

An anime site where you can browse by studio and revisit [your last 20 shows](https://github.com/mridulwav/yoruwav/blob/main/frontend/src/services/recentlyViewedService.ts) without signing in. The cat on the CRT is Yoru.

**[02 · CoolAf](https://github.com/mridulwav/CoolAf)** &nbsp; `x86 assembly` `C` `QEMU`

How does a computer print its first line of text? My [two-stage bootloader](https://github.com/mridulwav/CoolAf/blob/main/stage2.asm) switches the CPU into 32-bit protected mode and hands control to a tiny C kernel.

**[03 · UCBS Attendance](https://github.com/mridulwav/UCBS-Attendance-app)** &nbsp; `Flutter` `Dart` `Supabase`

I helped build a face recognition app for my college. Teachers can manage class sessions, and students can check in and see their attendance history.

## 放課後　After class

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="./assets/shimla-still.png">
  <img align="right" width="31%" src="./assets/shimla-express.gif" alt="A pixel-art train crossing a viaduct above Shimla at night">
</picture>

**On my desktop**<br>
Arch Linux, Neovim and a habit of turning everything Gruvbox orange. Even the Arch logo.

**On my workbench**<br>
An ESP32 and a 0.96-inch OLED. I’m trying to squeeze a clock and a GIF player onto 128 × 64 pixels.

**In Blender**<br>
I’m modelling a room from the early 2000s for [my portfolio](https://github.com/mridulwav/about-me). I want you to be able to click the boombox, put on a track and watch the snow fall outside.

<br clear="all">

---

<details>
<summary><strong>⏏ &nbsp; 隠しトラック &nbsp; / &nbsp; Hidden track</strong> &nbsp; · &nbsp; What’s at <code>0xB8000</code>?</summary>

That’s where [my kernel](https://github.com/mridulwav/CoolAf/blob/main/kernel.c) writes its greeting directly to VGA text memory.

> Welcome to MridulOS Kernel in C!

```c
video[i * 2] = msg[i];
video[i * 2 + 1] = 0x1F;
```

Each character gets two bytes. The first holds the character. The second sets its colours. I picked white on blue. Even I take a break from orange sometimes.

</details>

<p align="center"><samp>今夜の放送はここまで。また明日。 &nbsp; ☾</samp></p>
