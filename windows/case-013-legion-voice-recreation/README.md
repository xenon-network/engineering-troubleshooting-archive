# Case 013: Recreating Legion's Voice from Mass Effect for a Text-to-Speech Script

**Investigation date:** April–May 2026 (days not recorded)
**Status:** Unresolved
**Environment:** Windows PC; Python with `edge-tts` and `deep_translator`; OpenVoice; Audacity (Russian interface); Legendary Explorer 6.5

## Summary

The goal was to make speech from an own text-to-speech script sound like Legion, the geth character in Mass Effect. OpenVoice tone conversion was tried with code effects, then Audacity distortion and a treble boost, which only made the voice sharper and louder. The Vocoder steps the assistant gave cannot work as written, and no accepted Legion voice is recorded. No game files, voice audio or voice models are published: the source is an actor's performance.

## Hypotheses and verdicts

| Hypothesis | Origin | Test by the investigator | Verdict | Evidence |
|---|---|---|---|---|
| Distortion with boosted highs brings the voice close to Legion | AI | Applied in Audacity | Refuted (reported): the voice only became sharper and louder | Step 4 |
| The label "Жёсткость" in the Russian interface is the Drive control | AI | Both versions of the dialog captured | Refuted: Drive belongs to hard clipping, Hardness to soft clipping | Step 4, Sources |
| A Vocoder on two selected tracks, voice and noise, gives the geth timbre | AI | Not recorded | Refuted by the manual: the Vocoder takes one stereo track | Step 5, Sources |
| OpenVoice can move a synthetic voice towards a Legion reference | Investigator | Conversion pipeline | Unverified: files were produced, their quality is not recorded | Step 2 |
| Quiet music behind the reference fragments lowers the result | Investigator | Not isolated | Unverified | Step 3 |

## Chronology

Evidence tags: `log` text pasted into the chat, `screenshot` screenshot, `reported` the investigator's statement only, `second-hand` known only from the assistant's text. `AI` marks a statement by the assistant and `analysis` an inference made while writing this case.

**1. The starting script.** `log` The investigator's script translated each English line to Russian, spoke the pair with two `edge-tts` voices and appended the audio to a numbered MP3 as it arrived, so the file grew line by line:

```python
with open(final_output_path, "ab") as final_file:
    async for chunk in communicate_en.stream():
        if chunk["type"] == "audio":
            final_file.write(chunk["data"])
```

**2. OpenVoice.** `log` The code loaded OpenVoice's `se_extractor` and `ToneColorConverter`. `second-hand` A female base voice was lowered by 5 semitones, converted towards a Legion reference and passed through code effects (bitcrusher, flanger, reverb), with the settings tagged in the output file names. A voice clone made with VMEG was also described as working stably.

**3. Reference audio.** `reported` The Legion fragments available as reference contained quiet ambient music. Legendary Explorer 6.5 was started to get clean lines from the game; no extraction is recorded.

**4. Distortion and equaliser in Audacity.** `AI` The assistant asked for soft clipping with Drive 15–25 and a high-pass filter. `screenshot` The Drive settings captured use hard clipping with make-up gain 50:

![Audacity distortion dialog set to hard clipping with Drive 50 and make-up gain 50](evidence/distortion_settings.webp)

![Audacity distortion dialog set to hard clipping with Drive 25 and make-up gain 50](evidence/distortion_settings2.webp)

The soft clipping dialog has no Drive, only Hardness (`Жёсткость`). `AI` The assistant called it the translated name of Drive, which it is not.

![Labels of the soft clipping dialog listing clipping threshold, hardness and make-up gain](evidence/hardness_drive_parameters.webp)

`screenshot` Instead of a high-pass filter, treble was raised by 12 dB:

![Audacity Bass and Treble dialog with treble raised by 12 dB](evidence/low_and_high_frequences_settings.webp)

`reported` The voice only sounded sharper and louder. `analysis` That is what make-up gain and a treble boost do; neither adds the carrier signal that a vocoder effect uses.

**5. Vocoder.** `screenshot` The list of effects captured here offers no Vocoder:

![Audacity effects list with Wahwah, Distortion, Compressor, Bass and Treble, Limiter, Reverb and Phaser](evidence/audacity_effects_menu.webp)

`AI` The assistant said to make a white-noise track, select it together with the voice track and set "Carrier" and "Modulator" in the Vocoder. `analysis` The Audacity manual describes a different input: one stereo track, with the voice in the left channel and the carrier in the right. So the noise track goes under the voice track, the two are joined with "Make Stereo Track", and then Vocoder is applied. Neither procedure is recorded as tried.

**6. Cloning services.** `AI` Asked about free voice cloning, the assistant named Chatterbox, ElevenLabs and OpenVoice. None of them is recorded as tried on the processed audio.

## Open questions

- Does the Vocoder on a stereo track give the geth timbre?
- Does a reference without background music improve the OpenVoice result?
- Did any OpenVoice or VMEG output sound close enough to keep?

## Sources

- Audacity manual, [Vocoder](https://www.audacityteam.org/manual/effects/distortion-and-modulation/vocoder): needs a stereo track, voice left and carrier right.
- Audacity, [Distortion](https://www.audacityteam.org/features/distortion/): Drive and Hardness are separate controls.
