# Sigmaboy Debug

Meteor Client addon for Minecraft/Fabric 1.21.11.

## Modules

- `spawner-finder`: highlights every loaded mob spawner with a red box and vertical beam.
- `region-map`: renders the DonutSMP region map overlay with your current position and direction.
- `sus-amethyst-cluster-finder`: marks dense amethyst cluster groups that may indicate an underground base.
- `sus-chunk-finder`: marks chunks with suspicious plant, amethyst, bee nest, or rotated deepslate signals.

The module scans client-loaded block entities, so it can mark spawners in caves, low layers, sky builds, and any other loaded chunk. It cannot reveal chunks that the client has not loaded.

## Build

```bash
./gradlew build
```

The addon jar is generated in `build/libs`.
