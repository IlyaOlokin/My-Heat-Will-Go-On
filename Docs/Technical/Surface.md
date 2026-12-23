# Surface and collision

[Technical index](README.md) · [Ice data and tools](Ice.md) · [Water](Water.md)

**Visual target.** A dryer leaves a round scoop. From the side, its rim
should follow a curve. At arm's length, small uneven patches inside the
scoop catch the light as the player turns. The wider silhouette of the
iceberg can retain its stylized low-poly planes.

## Give each detail a job

| Scale | What the player sees | How to make it |
| --- | --- | --- |
| Overall shape | Rim, depth, tunnels and the direction water can run | Edit the signed field and extract triangles |
| Curve across the cut | A continuous reflection through the hollow | Interpolate vertex normals from the field gradient |
| Local unevenness | Dimples and broken highlights on exposed ice | Stable normal maps, spatial variation in smoothness and a wetness mask |

A shader can change lighting. It cannot open a blocked drain or round a
stepped silhouette. Inspect a grazing view in a plain material before
tuning the normal map.

## Mesh extraction

1. Read a chunk's 33³ corner samples for 32³ cells, plus one sample on
   each side for gradients. A 35³ scratch block can be reused. Edits near
   boundaries must invalidate neighboring gradients, including diagonals.
2. Use [Marching Cubes](https://developer.nvidia.com/gpugems/gpugems3/part-i-geometry/chapter-1-generating-complex-procedural-terrains-using-gpu)
   at zero. On a crossing edge from `a` to `b`, place the vertex at
   `lerp(a, b, φa / (φa − φb))`. Evaluate the edge in canonical axis order.
   Reuse its vertex by the global starting corner and axis within the mesh.
3. Use a consistent ambiguity rule across shared faces. Consider
   [MC33 with the corrected interior test](https://www.jcgt.org/published/0008/03/01/)
   for cells with several possible connections. Use one canonical ordering
   and tie-break for exact saddles. Cache the resulting open face polygons
   and cell connections for the [water solver](Water.md).
4. Compute central differences at lattice corners, interpolate gradients
   along the edge, then normalize toward the open side. If the gradient
   vanishes, use a stable adjacent surface normal. For zero endpoints,
   deduplicate coincident vertices and drop zero-area triangles. Validate
   winding, including inside caves.
5. Update only meshes touched by a new revision. Store mesh positions
   relative to the chunk. Derive shading coordinates from the whole iceberg.
   Keep the same pitch across editable seams. Simplify a distant copy only
   after testing cracks, disappearing overhangs and the return to close view.

Field gradients use samples on **both** sides of a boundary. Recalculating
normals independently from the triangles of each chunk can make a grid
visible in specular light. Avoid unconstrained vertex smoothing after
extraction. It can shrink a channel while the water still flows through it.

## Ice material in Unity

Start with a shared lit Shader Graph material. Try opaque ice first, using
color and reflections to imply depth. Compare translucency later if the
look needs it. Store tuning parameters on the material. The ranges below
are starting values for an art pass.

| Input | Suggested starting treatment |
| --- | --- |
| Base color | Blend cloudy white and denser blue from the authored layer field. |
| Melted area | Sample the original shape at the current vertex. Use the depth cut into the original surface to fade from broad facets into smooth cut normals. Blend over roughly 1–2 samples. |
| Large ripples | One broad, low-strength normal pattern with 3–8 cm features to break up a perfect sphere. |
| Fine texture | A second weaker 3–10 mm layer only near the camera if the first is too smooth. Use mipmaps and fade with distance to limit sparkle. |
| Smoothness | Try 0.45–0.65 on frosted ice and 0.75–0.9 on wet cuts. Vary it slowly across the surface. |
| Freshness | A short-lived mask can follow recent brush contacts. Standing water can keep the contact rim wet. Losing this visual cache on load must not change the cut. |

Use [Shader Graph's Triplanar node](https://docs.unity3d.com/Packages/com.unity.shadergraph@17.0/manual/Triplanar-Node.html)
with normal mode for the normal maps. Supply positions in **iceberg-local
metres**, e.g. chunk-local vertex plus chunk offset, and the matching normal
in that space. Convert the result to the Lit graph's chosen normal space.
With an unrotated, unscaled root the axes match world axes, but the origin
moves with the ice. Test a pattern crossing a chunk boundary while the
iceberg rises. It must stay fixed to the cut.

Use the light direction and the viewing angle to move highlights. Keep
the underlying bump pattern still. Start with one triplanar layer and a
shared reflection environment. Add the second layer and richer reflections
only after a close-up comparison on target hardware. Keep a cheaper material
variant for the browser with identical geometry.

## Interaction and collision

Use Unity Mesh and MeshCollider components for the first nearby chunks.
Keep cave surfaces concave. Use one kinematic parent for moving ice if
required by the physics setup. Provide colliders around the player and
reachable landing areas. Use the signed field or its current triangles
for precise tool contact through caves. A distance-like field altered by
edits is no longer an exact distance oracle. Traverse candidate grid cells
and intersect the actual surface to avoid skipping thin walls.

Build the visible mesh and collision mesh from the same crossing positions.
A collider needs positions and indices only. Batch writes using Unity's
[Mesh API](https://docs.unity3d.com/6000.0/Documentation/ScriptReference/Mesh.AllocateWritableMeshData.html)
where profiling justifies it. Pool output buffers. Start with standard
[MeshCollider cooking](https://docs.unity3d.com/6000.0/Documentation/Manual/prepare-mesh-for-mesh-collider.html)
and measure its cost separately. Never recook the whole iceberg on a hit.

If the next collider is late, keep the previous nearby surface and its
collider paired until the replacement is ready. A tool can show immediate
heat or vapor while the batch finishes. Recheck support under the player
after a cut. Sliding and boot traction belong to player movement, independent
of the shader's smoothness.

## Inspect in the first playable scene

- Cut the same hollow at the center, face, edge and corner of a chunk.
  Watch its silhouette and highlight in motion. Look for cracks and hard seams.
- Sweep across a wall and stop. A cavity should stay put as the iceberg rises.
- Drain a narrow groove while standing on its rim. Confirm the visible outlet,
  the water path and the player's support agree after a reload.
- Compare the default lit material, smooth normals alone and the final
  normal-plus-smoothness pass at the same camera angle.
