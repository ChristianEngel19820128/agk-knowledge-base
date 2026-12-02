# Collision and object geometry

Read when implementing custom collision shapes, animated scale, hit detection or multipart object ownership. The existing evidence is about custom game geometry; it does not demonstrate a defect in AGK built-in sprite collision or physics.

## COLL-001 — Track whether dimensions are already scaled

**Code-reviewed / selected local tests.** Use stored scaled dimensions directly when calculating bounds; do not multiply them by the scale again. If a custom collision shape is meant to follow animation, derive its current dimensions/radius from the current visual scale and a known reference size. For an initial nonzero scale: currentRadius = radiusAtSpawn × currentScale / scaleAtSpawn.

If gameplay deliberately uses a different hitbox, preserve that design. Do not treat visible pixels as an automatically correct collision shape.
[Collision topic: double scaling and animated geometry](../topics/collision-and-sprite-scaling.md)

## COLL-002 — Match collision test to the target shape

**Code-reviewed / locally tested (circle-to-chest case).** For circle vs axis-aligned rectangle, use the nearest point in the box to the circle center; compare distance to current radius. The nearest point handles edges, corners and centers inside the box. A circle derived from a sprite is an approximation, not pixel-perfect. Use circle-vs-circle where the target is circular; do not substitute the same target geometry everywhere.

Test contact boundaries and other target types separately; gameplay balance is independent of geometric correctness.
[Collision topic](../topics/collision-and-sprite-scaling.md) · [Circle/box experiment](../experiments/circle-vs-box-collision.md)

## COLL-003 — A missed projectile is not proof of tunneling

**Developer observation / Hypothesis.** First establish the actual motion segment, target geometry and discrete collision checks. A projectile that passes above an object is not evidence that it passed through it. Test fast-motion cases independently before changing collision algorithms.
[Collision topic](../topics/collision-and-sprite-scaling.md#5-a-missed-projectile-is-not-automatically-tunneling)

## COLL-004 — Multipart object ownership

**Open transfer candidate.** Movement, turret and collision ownership of the reference game's Alpha-Walker were locally tested, but a general reusable rule has not been extracted. Identify the owner of transforms, hit geometry and damage/state transitions before proposing shared logic; verify the actual implementation and select a narrow transferable example. No general architecture is confirmed by the intake alone.
[Accepted historical revision](https://github.com/ChristianEngel19820128/SonecBot/tree/18f92a965810763b552bd96649607c112f966238) · [Original candidate](https://github.com/ChristianEngel19820128/agk-knowledge-base/blob/c7d062db04ac4dcf2053a54c7b3b97e8de6dd885/TODO.md#L49)

Before changing storage of collidable objects, check external index handles, lifetime and event ownership; see [array reference](arrays-and-data-types.md).
