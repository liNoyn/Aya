# Aya and Harness

[日本語](HARNESS.ja.md) | [中文](HARNESS.zh-CN.md) | English

[Harness](https://github.com/liNoyn/Harness) lets LeviLamina client mods share data without linking each other. With it installed, Aya tells other mods which Java resource packs are in use and hands them the block pictures of the packs, so that a map or a preview can look like the world.

**For players:** Harness is optional. Install it next to Aya; there is nothing to set. On its own it changes nothing you see: the other mod has to support it too.

## What Aya shares

|Name|What|
|---|---|
|`harness.block-textures.v1`|a contract, not a name of Aya: the block pictures the packs replace, as PNG. Handed out when asked for, from any thread|
|`aya:active_packs`|JSON list, top first|
|`aya:switching`|`"1"` from the start of a switch until nothing changes any more|
|`aya:packs.changed`|event at the end of a switch or reload|
|`aya:api` (version 1)|table of functions; its `requestReload` may be called from any thread|
|`aya:open_packs`, `aya:reload`|the keys F6 and F3+T: other mods can press them, not rebind them|
|`aya:status`|a HUD line. Harness does not draw it; a HUD mod may|

During a switch the pictures before stay available until the new offer comes. If a Bedrock pack lies above the Java packs, you still get the picture of the Java pack.

## Example

The headers are in `Aya-SDK-0.2.0-beta.zip` under [Releases](https://github.com/liNoyn/Aya/releases), together with a complete sample mod. Your mod links neither Aya nor Harness and keeps running without them.

```cpp
#include "aya_harness.h"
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

The function runs once for the packs in use and again after every switch. Look for the contract, not for Aya: another mod may offer block pictures as well.

To ask only now and then which packs are in use, the functions of `Aya.dll` are enough, without Harness. They are described in the SDK.

## What was checked

Aya 0.2.0 beta with Harness 0.1.0 and a mod made for the test, and Aya without Harness. No published mod has been tried with it yet.

How Harness itself works is explained on [its page](https://github.com/liNoyn/Harness).
