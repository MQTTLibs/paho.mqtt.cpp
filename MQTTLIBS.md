# MQTTLibs collection notes

This repository contains a source snapshot of [Eclipse Paho C++](https://github.com/eclipse-paho/paho.mqtt.cpp) with local build
integration changes. It is an independent repository, not a GitHub fork or an
official upstream release. Preserve the existing source headers, license files
and copyright notices when redistributing it.

For current releases, support, security reports and upstream contribution rules,
consult the [original project](https://github.com/eclipse-paho/paho.mqtt.cpp). Do not infer that this snapshot tracks the
latest release from its repository name or upload date.

## Companion tools

- [Local broker lab](https://github.com/MQTTLibs/mqtt-local-lab): Docker Compose
  Mosquitto environment with a publish/subscribe smoke test.
- [Topic tools](https://github.com/MQTTLibs/mqtt-topic-tools): validate topic names
  and inspect subscription filter matching offline.
- [Telemetry simulator](https://github.com/MQTTLibs/mqtt-telemetry-simulator):
  reproducible JSON sensor fixtures and optional MQTT publishing.
- [Resources](https://github.com/MQTTLibs/mqtt-resources): protocol references,
  client selection and practical experiments.

These companion projects are separate tools; they do not change this library's
API, dependencies or license. Original build instructions follow in the README.

Türkçe: Bu repo, yerel derleme uyarlamaları içeren bağımsız bir kaynak kopyasıdır.
Güncel sürümler ve özgün katkı kuralları için yukarıdaki asıl projeyi inceleyin.
