# YuE2 Studio 5.5.1

Linux build of this fork: upstream **5.5.0** merged whole, with the fork's own work carried over - your own YuE2 GGUF model and your LoRA folders read in place, and a CUDA-12-only engine package still computing on every card.

## New from upstream 5.5.0

- **Hungarian and German** interfaces, hints and editor text.
- **LoRA training on Linux**: the training pack installs a Linux HOT-Step trainer build chosen by card and driver.
- **Microphone recording** into the library, a sound picker shared by Tools, song inputs and training material, and voice-sample trimming on a waveform.
- **ACE-Step from Create**: planner-written captions and lyrics, a choice of synthesis model per song, and all seven tasks; **MiniMax Music3** structured captions with the prompt checked before generating and per-song model files; **SoulX-Singer** beside RVC and Seed-VC.
- **Per-tool device choice** (Auto, card or CPU) for separation, MIDI, restoration, effects and related work, also through MCP.
- ROSVOT melody transcription, side-by-side compare with ratings, clicking karaoke lyrics to jump, and the rest of upstream 5.5.0's changelog.

## This fork, carried over

- **Your own YuE2 GGUF model can stay on any partition.** Settings - Models lists every `.gguf` in the folder you choose, beside the studio's download folder, and opens the chosen one where it lies. Community models still download into the studio's folder; removing a file takes it from whichever folder really holds it.
- **LoRA folders are read in place.** A folder kept for ComfyUI, a trainer or anything else is remembered and read again on every visit; its LoRAs are linked into the studio's adapter folder - a symbolic link across drives, a hard link on the same disk, never a copy of the weights unless no link can be made. Removing a LoRA deletes only its link.
- **A package carrying only the CUDA 12 engine build still computes on the card**, including on Turing-or-newer cards on driver 580+.
- **Agents** reach both through `models_own_folder`, `lora_folder_keep` and `lora_folder_forget`.

## Notes

- The engine binaries are upstream 5.5.0's pinned builds (yue2.cpp `e368dc58`, HOT-Step MIDI `a67f6cba`).
- This release attaches the Linux `.deb` only.
