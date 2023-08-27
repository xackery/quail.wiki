Horses are a buff that cause the player's model to mount a model using a bone.

Steps to add a custom horse:
- Ensure luclin models are enabled
- Create an NPC with ROOT_BODY bone at player mount point
- (unconfirmed required) Ensure NPC has all triangles flagged bit 16, aka Flags: 65536
- (unconfirmed impact) Use eq-core-dll's isMount flag to inject new race ID as IsAMount check
- race masks do not matter
- Horses are server side dictated, there's a horses database. The race, gender, and texture are described there, and they are correlated by horses.filename  is matched up to spells_new.teleport_zone, also effectid1 should be 113 for SE_SummonHorse
- There's a zone cache for summoned horses, so once you summon a horse in a zone, you need to change zones (and let the old zone shut down if you plan to re-enter) in order for the cache to be flushed. There's no reload method at this time.
- Ensure the race is either in globalload_char or the zone's race list