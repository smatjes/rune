- **`WindowHandle::set_transparent` switches an open macOS window between opaque and translucent.** The window, its
  content and its size stay; native `system_material`s show from the next frame on. An app whose see-through ground is
  a setting can open opaque windows and switch them when it is turned on. Other platforms ignore it.
