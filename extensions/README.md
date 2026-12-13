<!--
SPDX-FileCopyrightText: The Khronos Group Inc.
SPDX-License-Identifier: CC-BY-4.0
-->

# glTF Community Extensions

This directory contains community-contributed extensions to the glTF 2.0
specification. Each extension is maintained by its owning organization and is
independently licensed.
**Before using any extension, read and understand its license terms.** License
information is provided within each extension's folder.

For information on contributing an extension, see
[CONTRIBUTING.md](../CONTRIBUTING.md). For prefix registration instructions, see
[vendors/README.md](../vendors/README.md). New specifications should start from
the [extension template](./TEMPLATE.md).

## Available Extensions

| Extension Name | Organization | Description |
| :------------- | :----------- | :---------- |
| [GODOT_single_root](./GODOT/GODOT_single_root/README.md) | Godot Foundation | Flag files as having a single root node, skipping the implicit extra root node. |
| [MPEG_accessor_timed](./MPEG/MPEG_accessor_timed/README.md) | MPEG (ISO/IEC JTC 1/SC 29/WG 3) | Timed accessors for buffer data that changes over time (ISO/IEC 23090-14). |
| [MPEG_animation_timing](./MPEG/MPEG_animation_timing/README.md) | MPEG (ISO/IEC JTC 1/SC 29/WG 3) | Aligns glTF animations with media timelines (ISO/IEC 23090-14). |
| [MPEG_audio_spatial](./MPEG/MPEG_audio_spatial/README.md) | MPEG (ISO/IEC JTC 1/SC 29/WG 3) | Spatial audio sources, listener and reverb (ISO/IEC 23090-14). |
| [MPEG_buffer_circular](./MPEG/MPEG_buffer_circular/README.md) | MPEG (ISO/IEC JTC 1/SC 29/WG 3) | Circular buffers for timed data delivered by media pipelines (ISO/IEC 23090-14). |
| [MPEG_media](./MPEG/MPEG_media/README.md) | MPEG (ISO/IEC JTC 1/SC 29/WG 3) | Media items and alternatives referenced by other MPEG extensions (ISO/IEC 23090-14). |
| [MPEG_mesh_linking](./MPEG/MPEG_mesh_linking/README.md) | MPEG (ISO/IEC JTC 1/SC 29/WG 3) | Links a dependent mesh to a shadow mesh (ISO/IEC 23090-14). |
| [MPEG_scene_dynamic](./MPEG/MPEG_scene_dynamic/README.md) | MPEG (ISO/IEC JTC 1/SC 29/WG 3) | Dynamic scene description updates carried as timed media (ISO/IEC 23090-14). |
| [MPEG_texture_video](./MPEG/MPEG_texture_video/README.md) | MPEG (ISO/IEC JTC 1/SC 29/WG 3) | Video textures linked to media tracks and timed accessors (ISO/IEC 23090-14). |
| [MPEG_viewport_recommended](./MPEG/MPEG_viewport_recommended/README.md) | MPEG (ISO/IEC JTC 1/SC 29/WG 3) | Timed recommended viewport information for cameras (ISO/IEC 23090-14). |

Every PR that adds an extension must also add its row to this table, in
alphabetical order by extension name.
