## Creating a protocol for a new major version
Here's a template to be copied when creating new protocol transformers for the very latest (!) Minecraft version. **Only differences when [compared to ViaVersion](https://github.com/ViaVersion/ViaVersion/wiki/ViaVersion-development) are commented.**

### Main protocol class
In the main protocol class, the transformation direction is of course the other way around, so
```java
public final class Protocol1_19To1_19_1 extends BackwardsProtocol<ClientboundPackets1_19, ClientboundPackets1_19_1, ServerboundPackets1_19, ServerboundPackets1_19_1> {
```
from ViaVersion would become the following in ViaBackwards:
```java
public final class Protocol1_19_1To1_19 extends BackwardsProtocol<ClientboundPackets1_19_1, ClientboundPackets1_19, ServerboundPackets1_19_1, ServerboundPackets1_19> {
```

```java
    // ...
    // ViaBackwards uses its own mappings and also needs a translatablerewriter for translation mappings
    public static final BackwardsMappings MAPPINGS = new BackwardsMappings("1.x", "1.y", Protocol1_xTo1_y.class, true); // Uses the ViaVersion protocol class as a parameter!
    private final TranslatableRewriter translatableRewriter = new TranslatableRewriter(this);

    @Override
    protected void registerPackets() {
        // Make sure this protocol's mappingdata is loaded after ViaVersion has loaded theirs, since VB depends on it instead of duplicating all the data
        executeAsyncAfterLoaded(Protocol1_20To1_19_1.class, () -> {
            MAPPINGS.load();
            entityRewriter.onMappingDataLoaded();
        });

        // Registers translatable mappings
        translatableRewriter.registerComponentPacket(ClientboundPacketsOld.ACTIONBAR);
        translatableRewriter.registerComponentPacket(ClientboundPacketsOld.TITLE_TEXT);
        translatableRewriter.registerComponentPacket(ClientboundPacketsOld.TITLE_SUBTITLE);
        translatableRewriter.registerBossBar(ClientboundPacketsOld.BOSSBAR);
        translatableRewriter.registerDisconnect(ClientboundPacketsOld.DISCONNECT);
        translatableRewriter.registerTabList(ClientboundPacketsOld.TAB_LIST);
        translatableRewriter.registerOpenWindow(ClientboundPacketsOld.OPEN_WINDOW);
        translatableRewriter.registerCombatKill(ClientboundPacketsOld.COMBAT_KILL);
        translatableRewriter.registerPing();
        // And more, like chat messages

        // ...
        // The sound rewriter also needs to register stop sound and named sound packets for the manual id mappings
        final SoundRewriter soundRewriter = new SoundRewriter(this);
        soundRewriter.registerStopSound(ClientboundPacketsOld.STOP_SOUND);
        soundRewriter.registerSound(ClientboundPacketsOld.SOUND);
        soundRewriter.registerSound(ClientboundPacketsOld.ENTITY_SOUND);
        soundRewriter.registerNamedSound(ClientboundPacketsOld.NAMED_SOUND);
    }

    @Override
    public void init(final UserConnection user) {
        addEntityTracker(user, new EntityTrackerBase(user, Entity1_zTypes.PLAYER, true)); // Needs the `true` at the end to store more entity data
    }

    @Override
    public TranslatableRewriter getTranslatableRewriter() {
        return translatableRewriter;
    }
```

Mapping new to old entity types has to be done in code, same for their metadata and particle data. Most other registry type mappings (blocks, sounds, items, simple particles, enchantments, ...) are done via the json mappings.

### Diff mappings
#### Wildcard blockstate mappings
Instead of manually mapping every single property iteration of a blockstate, use:
```json
"minecraft:mangrove_wood": "minecraft:acacia_wood[",
```

The `[` at the end signalized that properties are copied across the mappings.