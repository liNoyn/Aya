# Kiln and Harness

[日本語](HARNESS.ja.md) | [中文](HARNESS.zh-CN.md) | English

[Harness](https://github.com/liNoyn/Harness) lets LeviLamina client mods share data without linking each other. With it installed, Kiln tells other mods which Java resource packs are in use and hands them the block pictures of the packs, so that a map or a preview can look like the world.

**For players:** Harness is optional. Install it next to Kiln; there is nothing to set. On its own it changes nothing you see: the other mod has to support it too.

## What Kiln shares

|Name|What|
|---|---|
|`harness.block-textures.v1`|a contract, not a name of Kiln: the block pictures the packs replace, as PNG. Handed out when asked for, from any thread|
|`kiln:active_packs`|JSON list, top first|
|`kiln:switching`|`"1"` from the start of a switch until nothing changes any more|
|`kiln:packs.changed`|event at the end of a switch or reload|
|`kiln:api` (version 1)|table of functions; its `requestReload` may be called from any thread|
|`kiln:open_packs`, `kiln:reload`|the keys F6 and F3+T: other mods can press them, not rebind them|
|`kiln:status`|a HUD line. Harness does not draw it; a HUD mod may|

During a switch the pictures before stay available until the new offer comes. If a Bedrock pack lies above the Java packs, you still get the picture of the Java pack.

## Example

The headers are in `Kiln-SDK-0.2.0-beta.zip` under [Releases](https://github.com/liNoyn/Kiln/releases), together with a complete sample mod. Your mod links neither Kiln nor Harness and keeps running without them.

```cpp
#include "kiln_harness.h"
#include "harness/offers.hpp"

harness::Client      client;   // before the finder
harness::OfferFinder pictures;

void enable() {
    if (!client.connect("MyMod", "1.0.0")) return; // no Harness: go on without it
    pictures.start(client, HARNESS_CONTRACT_BLOCK_TEXTURES, [] {
        for (auto const& [item, resource] : pictures.resolve()) { // "textures/blocks/stone.png"
            auto const png = client.acquireResource(resource.c_str());
            if (png) { /* png.data(), png.size() */ }
        }
    }, /*onMainThread*/ true);
}

void disable() {
    pictures.stop(); // before close()
    client.close();
}
```

The function runs once for the packs in use and again after every switch. Look for the contract, not for Kiln: another mod may offer block pictures as well.

To ask only now and then which packs are in use, the functions of `Kiln.dll` are enough, without Harness. They are described in the SDK.

## What was checked

Kiln 0.2.0 beta with Harness 0.1.0 and a mod made for the test, and Kiln without Harness. No published mod has been tried with it yet.

How Harness itself works is explained on [its page](https://github.com/liNoyn/Harness).
