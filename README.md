# WhatsApp chat export format (.txt and .zip), by phone and language

A WhatsApp chat export is a plain text file where each message starts on a new line with the date, the time and the sender. On iPhone you always get a `.zip` with a file called `_chat.txt`; on Android you get a `.txt`, or a `.zip` if you included media. Photos and voice notes are separate files in the same `.zip`, named in the text where they were sent.

WhatsApp does not publish a specification for this file, and the layout changes with the phone and with its language and region settings. This page documents what we have seen while building a parser for these exports in English, Italian, Spanish, Portuguese, German and French. The examples are rebuilt from real exports, with invented names and messages. The same data in machine-readable form is in [`formats.json`](formats.json).

Last checked: December 2026. WhatsApp changes these strings from time to time; if you see a different one, please open an issue.

## What is in the export

| Exported from | You get | Name of the text file |
|---|---|---|
| iPhone, without media | a `.zip` with one `_chat.txt` | `_chat.txt` |
| iPhone, with media | a `.zip` with `_chat.txt` and one file per attachment | `_chat.txt` |
| Android, without media | a single `.txt` | `WhatsApp Chat with <name>.txt` (translated) |
| Android, with media | a `.zip` with the `.txt` and one file per attachment | `WhatsApp Chat with <name>.txt` (translated) |

The chat name is in the file name of the export, not inside the text. Translated prefixes we have seen: `WhatsApp Chat with`, `WhatsApp Chat -`, `WhatsApp-Chat mit`, `Chat de WhatsApp con`, `Conversa do WhatsApp com`, `Discussion WhatsApp avec`.

Zips made on a Mac can also contain `__MACOSX/` folders and `._` files. They are not part of the chat.

## One message per line, with a header

Each message starts with a header: date, time, sender. A message can continue on the next lines; a line without a header belongs to the message above it.

iPhone puts the date and time in square brackets and includes seconds:

```
[3/14/26, 9:41:05 AM] Sarah Miller: Hi Luca! Are we still on for Saturday?
[14/03/26, 09:41:05] Sarah Miller: Ciao Luca! Confermato sabato?
[14.03.26, 09:41:05] Sarah Miller: Hallo Luca! Bleibt es bei Samstag?
[14/03/2026, 09:41:05] Sarah Miller: Oi Luca! Ainda está de pé o sábado?
```

Android uses a dash between the time and the sender and has no seconds:

```
3/14/26, 9:41 AM - Sarah Miller: Hi Luca! Are we still on for Saturday?
14/03/26, 09:41 - Sarah Miller: Ciao Luca! Confermato sabato?
14.03.26, 09:41 - Sarah Miller: Hallo Luca! Bleibt es bei Samstag?
14/3/26, 9:41 a. m. - Sarah Miller: ¡Hola Luca!
14/03/2026 09:41 - Sarah Miller: Oi Luca! Ainda está de pé o sábado?
14/03/2026 à 09:41 - Sarah Miller: Salut Luca !
```

Things that break simple parsers:

- The date order follows the region setting. `3/4/26` is 4 March in most of Europe and 3 April in the United States. The file does not say which one it is. You can only be sure when a day is above 12 somewhere in the chat, or when the year comes first.
- The year can have two or four digits, and the separator can be `/`, `.` or `-`.
- Time can be 24-hour or 12-hour. 12-hour markers we have seen: `AM`, `PM`, `a. m.`, `p. m.`, and in German `vorm.` and `nachm.`.
- French and Portuguese Android exports can put a word between date and time (`à`, `às`), German sometimes `um`.
- iPhone exports put an invisible left-to-right mark (U+200E) before system lines and attachment tags. It is not visible in most editors, but it breaks exact string matching.

## Attachments

With media included, the text file points to each attachment by file name. The file itself is in the same zip.

| | Format | Example |
|---|---|---|
| iPhone | `<label: file>`, label translated | `<attached: 00000012-PHOTO-2026-03-14-13-02-44.jpg>` |
| Android | `file (note)`, note translated | `IMG-20260314-WA0003.jpg (file attached)` |

iPhone labels: `attached` (EN), `allegato` (IT), `adjunto` (ES), `anexado` (PT), `Anhang` (DE), `pièce jointe` (FR). Android notes: `file attached`, `file allegato`, `archivo adjunto`, `arquivo anexado`, `Datei angehängt`, `fichier joint`.

On iPhone a caption and one or more attachment tags can share a line: `2 photos <attached: …jpg> <attached: …jpg>`.

Voice notes are usually `.opus` files. Photos are usually `.jpg`, stickers `.webp`, videos `.mp4`.

## When media was not included

If the chat was exported without media, each attachment becomes a placeholder line. The wording depends on the language and sometimes on the attachment type.

| Language | Generic placeholder | Examples by type |
|---|---|---|
| English | `<Media omitted>` | `image omitted`, `audio omitted`, `video omitted` |
| Italian | `<Media omessi>` | `immagine omessa`, `audio omesso`, `messaggio vocale omesso` |
| Spanish | `<Multimedia omitido>` | `imagen omitida`, `audio omitido` |
| Portuguese | `<Mídia oculta>`, `<Arquivo de mídia oculto>` | `imagem ocultada`, `áudio ocultado` |
| German | `<Medien ausgeschlossen>` | `Bild weggelassen`, `Audio weggelassen` |
| French | `<Médias omis>` | `image absente`, `audio omis` |

Exports from WhatsApp Web wrap the typed placeholders in angle brackets (`<immagine omessa>`); exports from the phone usually do not.

## Deleted and edited messages, system lines

| Language | Deleted | Edited (added at the end of the message) |
|---|---|---|
| English | `This message was deleted` | `<This message was edited>` |
| Italian | `Questo messaggio è stato eliminato` | `<Questo messaggio è stato modificato>` |
| Spanish | `Se eliminó este mensaje` | `<Se editó este mensaje.>` |
| Portuguese | `Mensagem apagada`, `Esta mensagem foi apagada` | `<Mensagem editada>` |
| German | `Diese Nachricht wurde gelöscht.` | `<Diese Nachricht wurde bearbeitet.>` |
| French | `Ce message a été supprimé` | `<Ce message a été modifié>` |

The first line of most chats is the end-to-end encryption notice, for example `Messages and calls are end-to-end encrypted.` On Android it has no sender; on iPhone it is attributed to a participant. Other system lines cover security code changes, disappearing messages, calls and shared locations.

## Questions people ask

**How do I open a WhatsApp chat export?**
Unzip it and open the `.txt` (`_chat.txt` on iPhone) in any text editor. You will see the messages in order, but photos appear only as file names, so you need a viewer or converter that reads the whole `.zip` to see them next to their messages.

**Why does my export say `<Media omitted>` instead of showing photos?**
The chat was exported without media. Export it again and choose With all media (iPhone) or Include media (Android).

**Is the date day/month or month/day?**
It follows the region setting of the phone that made the export, and the file does not say which. Look for a day above 12 in the chat to tell them apart.

**Can I import the .txt back into WhatsApp?**
No. WhatsApp has no option to read an exported chat back into the app.

## Licence

Text and data: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). You can reuse them anywhere with a link back.

## About

Maintained by [Amberword](https://amberword.com/), which turns an exported WhatsApp chat into a PDF with photos, dates and page numbers, right in your browser. The text and photos of the chat stay on your device; voice notes are sent out only if you choose to have them transcribed.
