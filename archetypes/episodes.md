---
{{- if eq .File.TranslationBaseName "_index" }}
title: "Episodes"
{{- else }}
title: "{{ replace .File.ContentBaseName "-" " " | strings.FirstUpper }}"
# A sentence or two for the page, search results and podcast apps.
description: ""
date: {{ .Date }}
# The number of the episode.
# number: 1
# How long it runs, in quotes: "58:20" or "1:12:04".
duration: ""
# A file in static/, or a full address with its size in bytes as audioBytes.
audio: "/audio/{{ .File.ContentBaseName }}.mp3"
# audioBytes: 12345678
# A square picture in assets/. The show artwork is used without one.
# cover: /covers/{{ .File.ContentBaseName }}.png
# guests:
#   - name: Ansel Pryce
#     role: buoy keeper
# chapters:
#   - { at: "0:00", title: Introduction }
# A WebVTT file in static/.
# transcript: "/transcripts/{{ .File.ContentBaseName }}.vtt"
# Hugo leaves out drafts. Remove this line when the episode is ready.
draft: true
{{- end }}
---
