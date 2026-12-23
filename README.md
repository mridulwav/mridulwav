![mridulwav — a glowing CRT, a cassette player and the lights of Shimla](./mridulwav.png)

# Hey, I’m Mridul Sharma

Some nights I’m building an anime player in React. Other nights I’m writing x86 assembly just to get a computer to say hello.

I’m a final-year BCA student at **Himachal Pradesh University** in Shimla, India. I previously interned at **Fusion Cards**, where I worked on Flutter apps and backend services with Node.js, AWS Lambda and PostgreSQL.

## Side A · Selected projects

<p align="center">
  <a href="https://github.com/mridulwav/yoruwav"><img src="./assets/yoruwav.webp" width="32%" alt="Yoruwav — Yoru the headphone cat with a stack of anime tapes"></a>
  <a href="https://github.com/mridulwav/CoolAf"><img src="./assets/coolaf.webp" width="32%" alt="CoolAf — a glowing terminal and a sleeping cat"></a>
  <a href="https://github.com/mridulwav/UCBS-Attendance-app"><img src="./assets/ucbs.webp" width="32%" alt="UCBS Attendance — a phone and a classroom register"></a>
</p>

**[01 · Yoruwav](https://github.com/mridulwav/yoruwav)** &nbsp; `React` `TypeScript` `Fastify` `Supabase`

My anime streaming site. You can browse by studio and jump back to [the last 20 shows you opened](https://github.com/mridulwav/yoruwav/blob/main/frontend/src/services/recentlyViewedService.ts) without signing in. The cat on the monitor up top is Yoru.

**[02 · CoolAf](https://github.com/mridulwav/CoolAf)** &nbsp; `x86 assembly` `C` `QEMU`

I wanted to know what happens between the power button and the first line of text. My [two-stage bootloader](https://github.com/mridulwav/CoolAf/blob/main/stage2.asm) switches the CPU into 32-bit protected mode and hands control to a tiny C kernel.

**[03 · UCBS Attendance](https://github.com/mridulwav/UCBS-Attendance-app)** &nbsp; `Flutter` `Dart` `Supabase`

I helped build a face recognition app for my college. Teachers can manage class sessions, and students can check in and see their attendance history.

## Side B · After hours

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="./assets/shimla-still.png">
  <img align="right" width="31%" src="./assets/shimla-express.gif" alt="A pixel-art train crossing a viaduct above Shimla at night">
</picture>

**On my desktop**<br>
Arch Linux, Neovim and a habit of turning everything Gruvbox orange.

**On my workbench**<br>
An ESP32 and a 0.96-inch OLED. I’m trying to squeeze a clock and a GIF player onto 128 × 64 pixels.

**In Blender**<br>
I’m modelling a room from the early 2000s for [my portfolio](https://github.com/mridulwav/about-me). I want you to be able to click the boombox, put on a track and watch the snow fall outside.

<br clear="all">

---

<details>
<summary><strong>⏏ &nbsp; Hidden track</strong> &nbsp; · &nbsp; What’s at <code>0xB8000</code>?</summary>

That’s where [my kernel](https://github.com/mridulwav/CoolAf/blob/main/kernel.c) writes its greeting directly to VGA text memory.

> Welcome to MridulOS Kernel in C!

```c
video[i * 2] = msg[i];
video[i * 2 + 1] = 0x1F;
```

Each character gets two bytes. The first holds the character. The second sets its colours. I picked white on blue. Even I take a break from orange sometimes.

</details>
