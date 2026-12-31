# KhmerClubTyping: typing engine fix

Base: `khmertyping/khmertyping.github.io`, commit e4fbfe7 (31 Dec 2026). The uploaded zip held only a redirect page.

## Root causes (reproduced in Chromium on the original)
1. **IME composition broken.** The hidden field was emptied on every input event, so a composing (Android-style) keyboard re-sent the whole word: `ខោះ`, `រឿង`, `ភាសាខ្មែរ` stalled after one letter and piled up false errors.
2. **Two-character keys cut in half** (`ោះ េះ ាំ ុំ ុះ`). The key-press handler took `event.key` and cancelled the browser's own text. When the key press reports only the first character, the second is lost. Simulated; which real keyboards report this way is not verified.
3. **Stale pending vowel.** `េ` held back to merge into `ោ`/`ើ` survived Backspace and new exercises, so the next correct vowel was rejected.
4. **Phones blocked by design**: the field was disabled until a hardware key was pressed.

Not a cause: NFC/NFD. No Khmer code point changes under either. Text is still normalised to NFC on both sides for mixed Latin text.

## What changed (`index.html` only)
- One input engine. Keys from a Khmer keyboard go to the hidden field and the exact text is read back; a Latin physical keyboard in NiDA mode is still mapped by key position.
- The field is not cleared during composition; only the difference is scored, including IME deletions.
- Backspace cancels a pending `េ` first. Arrow, Home, End, Delete and undo/select-all keys are ignored.
- Grapheme splitting keeps the Khmer syllable rule. `Intl.Segmenter` is used for non-Khmer text, with a code-point fallback. It is not used for Khmer: it merges the bare vowels in drills with the preceding space, and many browsers split `្` clusters.
- Phone keyboards are enabled. To block them again set `REQUIRE_HARDWARE_KEYBOARD=true`.
- Lessons, layouts, scoring formulas, progress storage and UI are unchanged.

## Test results (headless Chromium, final build)
| Section | Passed | Failed |
|---|---|---|
| Unicode: letters, signs, consonant+vowel, subscripts, segmentation | 224 | 0 |
| Word list, 5 input methods | 114 | 0 |
| All 102 lessons x 5 input methods | 510 | 0 |
| Library exercises (first ~90 characters), 3 methods | 177 | 0 |
| Mistakes, Backspace, editing keys | 94 | 0 |
| Game modes, pause, focus, saving | 13 | 0 |
| Score parity with the original (physical NiDA typing) | 23 | 0 |
| Phone emulation | 9 | 0 |
| Speed | 2 | 0 |
| **Total** | **1166** | **0** |

Input methods: US physical keyboard, Khmer keyboard, Khmer keyboard reporting one character per key press, composing virtual keyboard, non-composing virtual keyboard.

Control: the original failed 129 of 328 checks in an earlier version of the Unicode, errors, modes and phone sections (many share one cause, including the phone block).

Speed: typically 1-5 ms slower per keystroke than the original in the test harness.

Review: a separate agent that did not write the fix tried to break it. It found cursor keys wiping progress, Backspace after a wrong space removing a correct letter, and Ctrl+Backspace erasing a word. All three are fixed and now tested.

Run: `cd tests && python3 test_typing.py ../game/index.html` (needs Python Playwright + Chromium).

## Real-device testing
**None.** No Android or iPhone, no real Gboard, no Windows/macOS Khmer keyboard, no Firefox or Safari. All results are simulation. Firebase sign-in was not tested.

Please check on a real Android phone and a Windows Khmer keyboard: type `ខោះ ចេះ រឿង ស្រះ កុំព្យូទ័រ`, make a mistake, use Backspace.

## Known limits
- Typing order is strict: `ំ` before `ុ` is rejected, and `ុ` is not accepted for `៊`/`៉`. Accepted as before: `េ`+`ា` = `ោ`, `េ`+`ី` = `ើ`, `្ត` for `្ដ`.
- A held-back `េ` gives no on-screen feedback until the next key.
- A syllable with a mistake stays red after correction and counts against accuracy (original behaviour).
- On phones, Backspace after a rejected character removes only that character. A physical keyboard steps back one, as before.
- A keyboard that autocorrects by deleting and retyping a word might count one mistake twice (simulated only).
- The on-screen guide shows NiDA, which may not match a phone keyboard.
- NiDA mapping for Latin keyboards has no AltGr layer. No current lesson or library text needs it.
