# Fin Assistant

A banking app prototype where you can send money by voice. The idea was a transfer you can finish without touching the screen.

## How the voice transfer works

1. The app asks "Who do you want to send money to?" out loud.
2. You say a name. It's matched against your phone contacts.
3. You say the amount.
4. To confirm, you say your secret confirmation word, which you set in the settings. Without it nothing is sent.

Speech recognition and text-to-speech run on the device. The conversation is a Cubit with one state per step, so it's clear what the app is waiting for at any moment.

## Other screens

- Biometric login
- Cards, transfers, spending categories with charts
- Banks and loans from the backend (`fin.maydongo.uz`)
- Profile

## Stack

Flutter, flutter_bloc, dio, speech_to_text, flutter_tts, flutter_contacts, local_auth, fl_chart, flutter_secure_storage.

```bash
flutter pub get
flutter run
```

Voice and contacts need microphone and contacts permission on a real device. They don't work in the emulator.
