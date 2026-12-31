This is a Blood package (`package.blood` + `.blood` files).
Run `blood guide` for syntax/laws, `blood guide std` for typed stdlib signatures, and `blood guide list` for all topics.
Run `blood check` and `blood test` after edits (both auto-sync disk).

BloodVLC: a VLC-inspired media player CLI in Blood 0.0.28. FFmpeg
(ffprobe/ffplay) is the decode/playback backend — Blood has no
H.264/H.265/VP9/AV1/MP4 demuxer or decoder. The only pure-Blood media
parsing is the WAV header reader (`wav_parse` in main.blood).
Playlist lives in SQLite (`bloodvlc.db`, same sql/sql.sqlite pattern as
Shorty). Blood compiler here: /home/hatch/blood-028/toolchains/v0.0.28/blood.
