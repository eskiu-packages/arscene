# Changelog

All notable changes to this package are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow
[Semantic Versioning](https://semver.org/).

## [Unreleased]

### Added

- `ArStage.zoom` enlarges the camera picture and the scene together about the view's center.
  Needs the unreleased gpu.

### Changed

- `ArDepthCollider` keeps one body and gives it the new shape, so its id stays the same.

### Fixed

- Occlusion and depth collisions line up when ARCore's depth covers another part of the view than
  the picture.
- `ArPlacer` puts content on a wall or a ceiling along the surface's normal; it stood upright.
- `ArMarkers_on_change` can be called from its own handler.
- `ArStage` no longer releases a texture twice when the GPU cannot make the next one.

## [0.1.8] - 2026-12-26

### Changed

- Depends on ar 0.2.7 and scene 0.5.0.

## [0.1.7]

### Changed

- Depends on ar 0.2.6, scene 0.4.0, gpu 0.8.2, ui 0.9.0.
- `ArWorldMesh` gives a rebuilt piece's body its new shape instead of making another body. Needs `ScenePhysicsWorld_set_shape`, from the scene release after 0.3.1.

### Fixed

- `ArStage` keeps its textures over the frames that lack depth, semantics or confidence; each such gap left one more texture id in the scene.
- `ArWorldMesh` and `ArPlacer` free the meshes of the pieces and planes that go away, and use their nodes for the next ones; `ArWorldMesh_count` counts the pieces there are.
- `ArPlacer` makes a plane's mesh again only when its outline changes, not each frame.

## [0.1.6]

### Changed

- Depends on scene 0.3.1, ar 0.2.5, gpu 0.8.1 and ui 0.8.1.

## [0.1.5]

### Changed

- Depends on ui 0.8.0, gpu 0.8.0, scene 0.3.0 and ar 0.2.4.

## [0.1.4]

### Changed

- Depends on gpu 0.7.2 and scene 0.2.3.

## [0.1.3]

### Changed

- Depends on ar 0.2.3 and ui 0.7.0.

## [0.1.2]

### Added

- `<arscene/anchors>`: `ArAnchors` keeps nodes where they were put in the real world. Each gets
  an anchor of the session once tracking is normal, and the anchor's movement becomes the
  node's base (scene's `SceneNode.base`), so its position, animations, drags and physics stay
  in its parent's coordinates. Tries, their spacing and re-anchoring by distance are settings.

### Changed

- Depends on ar 0.2.2, scene 0.2.2 and ui 0.6.2.

## [0.1.1]

### Changed

- The package moved to the eskiu-packages organization; the old URL redirects. Depends on ar 0.2.1, scene 0.2.1, gpu 0.7.1 and ui 0.6.1.

## [0.1.0]

The first release. Needs Eskiu 0.15.1 or newer; brings ar 0.2.0, scene 0.2.0, gpu 0.7.0 and
ui 0.6.0.

### Added

- `ArStage`: each AR frame into a scene: the camera picture as the background, the device as
  the camera with the session's projection, depth occlusion, the light estimate.
- `ArPlacer`: tap to place (ViroARPlaneSelector): translucent planes, a ring at the middle of
  the view, placement facing the user at a scale, a shadow-catching floor, kinds of surface.
- `ArMarkers`: nodes on tracked images with found and lost events (ViroARImageMarker).
- `ArWorldMesh`: the LiDAR reconstruction as scene nodes, invisible occluders by default or
  shown in a color.
- `ArStage` passes the session's scene semantics to the scene, for semantic masks.
- Physics against the real world: `ArWorldMesh.physics` (a body per LiDAR piece) and
  `ArDepthCollider` / `ar_depth_triangles` (the depth image as a triangle body).
- `ArMarkers_add_object`: nodes on ARKit object targets (ViroARObjectMarker).
