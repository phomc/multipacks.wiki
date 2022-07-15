```json
{
    "type": "custom-models",
    "from": "assets/namespace/models",
    "outOfSpace": [
        {"id": "minecraft:diamond_hoe", "start": 1, "end": 100000000}
    ]
}
```

This post processing pass apply custom model IDs to ``from`` item models. If the allocator ran out of spaces, it will add spaces definitions in ``outOfSpace`` array (if exists) to allocator. The allocator is shared across all packs.
