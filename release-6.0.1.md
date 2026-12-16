# YuE2 Studio 6.0.1

Linux build of this fork: upstream **6.0.0** merged whole, with the fork's own work carried over - your own YuE2 GGUF model and your LoRA folders read in place, and a CUDA-12-only engine package still computing on every card.

## New from upstream 6.0.0

- **ACE Music V1 Flash**: a first song from one preset, a 30-second try before the full render, listen-while-generating where supported, and three Flash engines (Serveurperso's acemusic.cpp, HOT-Step, audio.cpp) with ten presets to compare before downloading more weights. Optional ABC-score-first composition, and a supplied score can be honoured.
- **More in Create**: try a favourite song on another engine, a full-screen lyrics/style editor, Ruach Studio FTW 4.6B v1 or v2, Flash LM and sound adapters trained from the training panel, cover with another model, continue a short YuE2 excerpt.
- **Tools and library**: compare recordings on the same charts, find the passages worth listening to, read the Richness and Mastering measurements, process a single stem and recombine it, a Harmonizer, album-folder import, moving the whole library to another drive, tray playback controls, and more.
- **Everywhere else**: ten new visualizer effects, MCP tools for Flash profiles and sound analysis, a port override (`YUE_STUDIO_PORT`), persistent library filters, and dozens of fixes - see upstream's 6.0.0 entry in the changelog.
- Upstream now brands the project **Ultimate Music Studio (UMS)**; the package, installer and app directory keep the YuE2 Studio name, so your installation updates as usual.

## This fork, carried over

- **Your own YuE2 GGUF model can stay on any partition.** Settings - Models lists every `.gguf` in the folder you choose, beside the studio's download folder, and opens the chosen one where it lies. Community models still download into the studio's folder; removing a file takes it from whichever folder really holds it.
- **LoRA folders are read in place.** A folder kept for ComfyUI, a trainer or anything else is remembered and read again on every visit; its LoRAs are linked into the studio's adapter folder - a symbolic link across drives, a hard link on the same disk, never a copy of the weights unless no link can be made. Removing a LoRA deletes only its link.
- **A package carrying only the CUDA 12 engine build still computes on the card**, including on Turing-or-newer cards on driver 580+.
- **Agents** reach both through `models_own_folder`, `lora_folder_keep` and `lora_folder_forget`.

## Notes

- The engine binaries are upstream 6.0.0's pinned builds (yue2.cpp `90bbf9a4`, HOT-Step MIDI `60b27f5c`).
- This release attaches the Linux `.deb` only.
