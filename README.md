# Game-puzzle
Generate 
name: Build APK
on: [push, workflow_dispatch]
jobs:
  apk:
    runs-on: ubuntu-latest
    defaults:
      run:
        shell: bash
    steps:
      - uses: actions/checkout@v4
      - run: unzip -o puzzle_blast_phase1.zip
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'
      - uses: subosito/flutter-action@v2
        with:
          channel: stable
      - run: |
          cd puzzle_blast
          flutter create --platforms=android --org com.example --project-name puzzle_blast .
          flutter pub get
          flutter test
          flutter build apk --release
      - uses: actions/upload-artifact@v4
        with:
          name: puzzle-blast-apk
          path: puzzle_blast/build/app/outputs/flutter-apk/app-release.apk
