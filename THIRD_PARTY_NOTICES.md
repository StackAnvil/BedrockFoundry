# Third-party notices

Bedrock Foundry's original source code is MIT licensed. Cargo dependencies retain
the licenses declared by their authors. `Cargo.lock` records the exact dependency
versions used by this application. Release archives include
`third-party-licenses.html` with the dependency license texts collected by cargo-about. No GPL or LGPL source from StackAnvil's Java
patches is included in this repository.

## Bedrock Services

Authentication and Minecraft service sessions use
[bedrock-services](https://github.com/cinnabar-mc/bedrock-services), pinned to
revision `cf4bfc5f59eaade09b0d075463e5f77b7d8c2e63`. It is MIT licensed. Its source
includes its own LICENSE and THIRD_PARTY_NOTICES.md in Cargo's dependency checkout.

## GPUI

[GPUI and GPUI Platform](https://github.com/zed-industries/gpui) 0.3.0 and
[GPUI Component](https://github.com/longbridge/gpui-kit) 1.1.0 provide the
desktop window, text rendering and controls. All three use the Apache-2.0
license.

## Minecraft content

BDS executables and Marketplace assets are downloaded separately from Microsoft
services. They are not part of this MIT-licensed source distribution. They
retain the licenses and terms of Mojang, Microsoft, and their respective creators.
