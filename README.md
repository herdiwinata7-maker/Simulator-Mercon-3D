# Simulator-Mercon-3D
Game Simulator Mercon 3D Indonesia Godot
from pathlib import Path
import zipfile, textwrap, os

root = Path("/mnt/data/Simulator_Mercon_3D")
(root / "scenes").mkdir(parents=True, exist_ok=True)
(root / "scripts").mkdir(parents=True, exist_ok=True)

project = """config_version=5

[application]
config/name="Simulator Mercon 3D Indonesia"
run/main_scene="res://scenes/Main.tscn"

[display]
window/size/viewport_width=1280
window/size/viewport_height=720
window/stretch/mode="canvas_items"

[rendering]
renderer/rendering_method="gl_compatibility"
renderer/rendering_method.mobile="gl_compatibility"
textures/default_filters/use_nearest_mipmap_filter=false
environment/defaults/default_clear_color=Color(0.48, 0.68, 0.86, 1)

[input]
move_forward={
"deadzone": 0.2,
"events": [Object(InputEventKey,"physical_keycode":87)]
}
move_back={
"deadzone": 0.2,
"events": [Object(InputEventKey,"physical_keycode":83)]
}
move_left={
"deadzone": 0.2,
"events": [Object(InputEventKey,"physical_keycode":65)]
}
move_right={
"deadzone": 0.2,
"events": [Object(InputEventKey,"physical_keycode":68)]
}
jump={
"deadzone": 0.2,
"events": [Object(InputEventKey,"physical_keycode":32)]
}
sprint={
"deadzone": 0.2,
"events": [Object(InputEventKey,"physical_keycode":Shift)]
}
"""
(root / "project.godot").write_text(project)

main_scene = """[gd_scene load_steps=2 format=3]

[ext_resource type="Script" path="res://scripts/main.gd" id="1"]

[node name="Main" type="Node3D"]
script = ExtResource("1")
"""
(root / "scenes" / "Main.tscn").write_text(main_scene)

main_gd = r'''extends Node3D

const PLAYER_SCRIPT = preload("res://scripts/player.gd")

var player: CharacterBody3D
var hud: CanvasLayer
var money := 250
var inventory := {"Kembang Cahaya": 3, "Bintang Mini": 2, "Pelangi Virtual": 1}
var item_names := ["Kembang Cahaya", "Bintang Mini", "Pelangi Virtual"]
var item_index := 0
var selected_mode := false
var joystick := Vector2.ZERO
var sprinting := false
var day_time := 0.25
var info_label: Label
var money_label: Label
var inventory_label: Label
var shop_panel: Panel
var look_touch := -1
var move_touch := -1
var last_look := Vector2.ZERO

func _ready() -> void:
    _build_world()
    _build_player()
    _build_hud()
    _refresh_hud()
    Input.mouse_mode = Input.MOUSE_MODE_CAPTURED

func _build_world() -> void:
    var world_env := WorldEnvironment.new()
    var env := Environment.new()
    env.background_mode = Environment.BG_SKY
    env.sky = Sky.new()
    env.ambient_light_source = Environment.AMBIENT_SOURCE_COLOR
    env.ambient_light_color = Color(0.72, 0.78, 0.88)
    env.ambient_light_energy = 0.8
    env.tonemap_mode = Environment.TONE_MAPPER_FILMIC
    world_env.environment = env
    add_child(world_env)

    var sun := DirectionalLight3D.new()
    sun.rotation_degrees = Vector3(-48, -32, 0)
    sun.light_energy = 1.15
    sun.shadow_enabled = true
    add_child(sun)

    _box("Tanah Kampung", Vector3(0, -0.25, 0), Vector3(70, 0.5, 70), Color(0.25, 0.36, 0.19))
    _box("Jalan Kampung", Vector3(0, 0.015, 0), Vector3(7, 0.08, 70), Color(0.25, 0.25, 0.23))
    _box("Lapangan", Vector3(15, 0.03, -8), Vector3(19, 0.12, 18), Color(0.31, 0.43, 0.23))
    _box("Trotoar kiri", Vector3(-4.1, 0.08, 0), Vector3(1, 0.18, 70), Color(0.48, 0.46, 0.39))
    _box("Trotoar kanan", Vector3(4.1, 0.08, 0), Vector3(1, 0.18, 70), Color(0.48, 0.46, 0.39))

    # Rumah-rumah sederhana di sepanjang jalan
    for z in [-22, -10, 8, 22]:
        _house(Vector3(-10, 0, z), Color(0.78, 0.62, 0.43))
        _house(Vector3(10, 0, z + 4), Color(0.69, 0.73, 0.62))
    _house(Vector3(19, 0, -8), Color(0.82, 0.72, 0.48), true)
    _make_tree(Vector3(-17, 0, -5))
    _make_tree(Vector3(-16, 0, 15))
    _make_tree(Vector3(25, 0, 8))
    _make_tree(Vector3(24, 0, -20))
    _make_npc(Vector3(13, 0, -3), Color(0.2, 0.38, 0.8))
    _make_npc(Vector3(-7, 0, 12), Color(0.75, 0.25, 0.18))
    _box("Papan Area Simulasi", Vector3(0, 1.6, -29), Vector3(5, 2, 0.25), Color(0.12, 0.24, 0.16))
    _label3d("AREA SIMULASI VIRTUAL", Vector3(0, 1.6, -28.82))

func _box(n: String, pos: Vector3, size: Vector3, color: Color) -> MeshInstance3D:
    var body := StaticBody3D.new()
    body.name = n
    body.position = pos
    var mesh := MeshInstance3D.new()
    var box := BoxMesh.new()
    box.size = size
    mesh.mesh = box
    var mat := StandardMaterial3D.new()
    mat.albedo_color = color
    mat.roughness = 0.9
    mesh.material_override = mat
    body.add_child(mesh)
    var col := CollisionShape3D.new()
    var shape := BoxShape3D.new()
    shape.size = size
    col.shape = shape
    body.add_child(col)
    add_child(body)
    return mesh

func _house(pos: Vector3, wall_color: Color, shop := false) -> void:
    _box("Dinding Rumah", pos + Vector3(0, 1.4, 0), Vector3(7, 2.8, 6), wall_color)
    _box("Atap Rumah", pos + Vector3(0, 3.15, 0), Vector3(8, 0.35, 7), Color(0.34, 0.16, 0.12))
    _box("Pintu", pos + Vector3(0, 0.95, 3.04), Vector3(1.1, 1.9, 0.12), Color(0.25, 0.13, 0.07))
    if shop:
        _box("Papan Toko", pos + Vector3(0, 2.35, 3.12), Vector3(3.8, 0.55, 0.15), Color(0.1, 0.35, 0.18))
        _label3d("TOKO VIRTUAL", pos + Vector3(0, 2.35, 3.22))

func _make_tree(pos: Vector3) -> void:
    _box("Batang Pohon", pos + Vector3(0, 1.5, 0), Vector3(0.55, 3, 0.55), Color(0.3, 0.18, 0.08))
    var crown := MeshInstance3D.new()
    var sphere := SphereMesh.new()
    sphere.radius = 1.8
    sphere.height = 3.6
    crown.mesh = sphere
    crown.position = pos + Vector3(0, 3.8, 0)
    var mat := StandardMaterial3D.new()
    mat.albedo_color = Color(0.12, 0.34, 0.13)
    crown.material_override = mat
    add_child(crown)

func _make_npc(pos: Vector3, shirt: Color) -> void:
    var npc := Node3D.new()
    npc.position = pos
    add_child(npc)
    _npc_part(npc, Vector3(0, 1.05, 0), Vector3(0.55, 0.9, 0.3), shirt)
    _npc_part(npc, Vector3(0, 1.75, 0), Vector3(0.42, 0.42, 0.42), Color(0.72, 0.52, 0.37))
    _npc_part(npc, Vector3(-0.16, 0.15, 0), Vector3(0.18, 0.55, 0.2), Color(0.12, 0.12, 0.16))
    _npc_part(npc, Vector3(0.16, 0.15, 0), Vector3(0.18, 0.55, 0.2), Color(0.12, 0.12, 0.16))

func _npc_part(parent: Node3D, pos: Vector3, size: Vector3, color: Color) -> void:
    var m := MeshInstance3D.new()
    var b := BoxMesh.new()
    b.size = size
    m.mesh = b
    m.position = pos
    var mat := StandardMaterial3D.new()
    mat.albedo_color = color
    m.material_override = mat
    parent.add_child(m)

func _label3d(txt: String, pos: Vector3) -> void:
    var label := Label3D.new()
    label.text = txt
    label.position = pos
    label.font_size = 48
    label.modulate = Color.WHITE
    add_child(label)

func _build_player() -> void:
    player = CharacterBody3D.new()
    player.set_script(PLAYER_SCRIPT)
    player.position = Vector3(0, 1.2, 10)
    add_child(player)
    player.setup(self)

func _build_hud() -> void:
    hud = CanvasLayer.new()
    add_child(hud)
    var root := Control.new()
    root.set_anchors_and_offsets_preset(Control.PRESET_FULL_RECT)
    hud.add_child(root)

    money_label = _label(root, "Uang: 250 koin", Vector2(18, 14), Vector2(260, 42), 22)
    inventory_label = _label(root, "", Vector2(18, 58), Vector2(420, 36), 17)
    info_label = _label(root, "Jelajahi kampung dan coba simulasi virtual!", Vector2(0, 12), Vector2(520, 36), 18)
    info_label.anchor_left = 0.5
    info_label.anchor_right = 0.5
    info_label.position.x = -260
    info_label.horizontal_alignment = HORIZONTAL_ALIGNMENT_CENTER

    _button(root, "GANTI ITEM", Vector2(18, 108), Vector2(132, 48), _next_item)
    _button(root, "TOKO", Vector2(18, 164), Vector2(132, 48), _toggle_shop)
    _button(root, "GUNAKAN", Vector2(-166, -128), Vector2(148, 58), _use_item, true)
    _button(root, "LOMPAT", Vector2(-166, -62), Vector2(148, 52), _jump, true)
    _button(root, "SPRINT", Vector2(-166, -190), Vector2(148, 52), _toggle_sprint, true)

    var help := _label(root, "PC: WASD + mouse | HP: joystick kiri, geser kanan untuk melihat", Vector2(0, -28), Vector2(700, 24), 14)
    help.anchor_left = 0.5
    help.anchor_right = 0.5
    help.position.x = -350

    shop_panel = Panel.new()
    shop_panel.position = Vector2(170, 110)
    shop_panel.size = Vector2(280, 250)
    shop_panel.visible = false
    root.add_child(shop_panel)
    var shop_title := _label(shop_panel, "TOKO ITEM VIRTUAL", Vector2(12, 8), Vector2(250, 36), 19)
    _button(shop_panel, "Kembang Cahaya - 30", Vector2(12, 55), Vector2(250, 42), func(): _buy_item("Kembang Cahaya", 30))
    _button(shop_panel, "Bintang Mini - 50", Vector2(12, 103), Vector2(250, 42), func(): _buy_item("Bintang Mini", 50))
    _button(shop_panel, "Pelangi Virtual - 80", Vector2(12, 151), Vector2(250, 42), func(): _buy_item("Pelangi Virtual", 80))
    _button(shop_panel, "TUTUP", Vector2(12, 199), Vector2(250, 38), _toggle_shop)

func _label(parent: Control, txt: String, pos: Vector2, size: Vector2, font_size: int) -> Label:
    var l := Label.new()
    l.text = txt
    l.position = pos
    l.size = size
    l.add_theme_font_size_override("font_size", font_size)
    l.add_theme_color_override("font_color", Color.WHITE)
    l.add_theme_color_override("font_shadow_color", Color.BLACK)
    l.add_theme_constant_override("shadow_offset_x", 2)
    l.add_theme_constant_override("shadow_offset_y", 2)
    parent.add_child(l)
    return l

func _button(parent: Control, txt: String, pos: Vector2, size: Vector2, callback: Callable, bottom_right := false) -> void:
    var b := Button.new()
    b.text = txt
    b.size = size
    if bottom_right:
        b.anchor_left = 1
        b.anchor_right = 1
        b.anchor_top = 1
        b.anchor_bottom = 1
        b.position = pos
    else:
        b.position = pos
    b.add_theme_font_size_override("font_size", 16)
    b.pressed.connect(callback)
    parent.add_child(b)

func _refresh_hud() -> void:
    money_label.text = "Uang: %d koin" % money
    inventory_label.text = "Item: " + item_names[item_index] + " | Stok: " + str(inventory.get(item_names[item_index], 0))

func _next_item() -> void:
    item_index = (item_index + 1) % item_names.size()
    _refresh_hud()

func _toggle_shop() -> void:
    shop_panel.visible = not shop_panel.visible

func _buy_item(item: String, price: int) -> void:
    if money < price:
        info_label.text = "Uang virtual tidak cukup!"
        return
    money -= price
    inventory[item] = int(inventory.get(item, 0)) + 1
    info_label.text = item + " berhasil dibeli!"
    _refresh_hud()

func _use_item() -> void:
    var item: String = item_names[item_index]
    if int(inventory.get(item, 0)) <= 0:
        info_label.text = "Stok habis. Kunjungi toko virtual."
        return
    inventory[item] -= 1
    _spawn_virtual_effect()
    money += 5
    info_label.text = "Efek " + item + " berhasil ditampilkan! +5 koin"
    _refresh_hud()

func _spawn_virtual_effect() -> void:
    var fx := Node3D.new()
    fx.position = player.global_position + -player.global_transform.basis.z * 5.0
    add_child(fx)
    var particles := GPUParticles3D.new()
    particles.amount = 90
    particles.lifetime = 1.7
    particles.one_shot = true
    particles.explosiveness = 1.0
    particles.emitting = true
    var sphere := SphereMesh.new()
    sphere.radius = 0.12
    sphere.height = 0.24
    var mat := StandardMaterial3D.new()
    mat.albedo_color = Color(1.0, 0.55, 0.12)
    mat.emission_enabled = true
    mat.emission = Color(1.0, 0.35, 0.05)
    sphere.material = mat
    particles.draw_pass_1 = sphere
    var process := ParticleProcessMaterial.new()
    process.direction = Vector3(0, 1, 0)
    process.spread = 180.0
    process.initial_velocity_min = 3.0
    process.initial_velocity_max = 8.0
    process.gravity = Vector3(0, -5, 0)
    process.scale_min = 0.35
    process.scale_max = 1.2
    particles.process_material = process
    fx.add_child(particles)
    var flash := OmniLight3D.new()
    flash.light_color = Color(1.0, 0.42, 0.12)
    flash.light_energy = 5.0
    flash.omni_range = 9.0
    fx.add_child(flash)
    get_tree().create_timer(2.2).timeout.connect(fx.queue_free)

func _jump() -> void:
    if player.is_on_floor():
        player.velocity.y = 6.0

func _toggle_sprint() -> void:
    sprinting = not sprinting
    info_label.text = "Sprint " + ("aktif" if sprinting else "nonaktif")

func _input(event: InputEvent) -> void:
    if event is InputEventMouseMotion and Input.mouse_mode == Input.MOUSE_MODE_CAPTURED:
        player.look_delta(event.relative)
    elif event is InputEventScreenTouch:
        if event.pressed:
            if event.position.x < get_viewport().get_visible_rect().size.x * 0.45:
                move_touch = event.index
                last_look = event.position
            elif event.position.y < get_viewport().get_visible_rect().size.y - 210:
                look_touch = event.index
                last_look = event.position
        else:
            if event.index == move_touch:
                move_touch = -1
                joystick = Vector2.ZERO
            if event.index == look_touch:
                look_touch = -1
    elif event is InputEventScreenDrag:
        if event.index == move_touch:
            var center := Vector2(115, get_viewport().get_visible_rect().size.y - 115)
            joystick = ((event.position - center) / 75.0).limit_length(1.0)
        elif event.index == look_touch:
            player.look_delta(event.relative * 0.75)

func get_move_input() -> Vector2:
    var keys := Input.get_vector("move_left", "move_right", "move_forward", "move_back")
    return keys if keys.length() > joystick.length() else joystick

func is_sprinting() -> bool:
    return sprinting or Input.is_action_pressed("sprint")

func _process(delta: float) -> void:
    day_time = fmod(day_time + delta * 0.002, 1.0)
    var sun := get_child(1) as DirectionalLight3D
    if sun:
        sun.rotation_degrees.x = -20.0 - 55.0 * sin(day_time * TAU)
        sun.light_energy = 0.25 + 0.9 * maxf(0.0, sin(day_time * TAU))
'''
(root / "scripts" / "main.gd").write_text(main_gd)

player_gd = r'''extends CharacterBody3D

var game
var camera: Camera3D
var pitch := 0.0
const WALK_SPEED := 4.5
const RUN_SPEED := 7.5
const JUMP_VELOCITY := 6.0
const MOUSE_SENSITIVITY := 0.0022

func setup(owner_game) -> void:
    game = owner_game
    var collider := CollisionShape3D.new()
    var capsule := CapsuleShape3D.new()
    capsule.radius = 0.38
    capsule.height = 1.8
    collider.shape = capsule
    add_child(collider)

    camera = Camera3D.new()
    camera.position = Vector3(0, 0.62, 0)
    camera.current = true
    camera.fov = 78.0
    add_child(camera)

func _physics_process(delta: float) -> void:
    if not is_on_floor():
        velocity.y -= 18.0 * delta
    if Input.is_action_just_pressed("jump") and is_on_floor():
        velocity.y = JUMP_VELOCITY

    var input_dir: Vector2 = game.get_move_input()
    var direction := (transform.basis * Vector3(input_dir.x, 0, input_dir.y)).normalized()
    var speed := RUN_SPEED if game.is_sprinting() else WALK_SPEED
    if direction:
        velocity.x = direction.x * speed
        velocity.z = direction.z * speed
    else:
        velocity.x = move_toward(velocity.x, 0.0, speed * 5.0 * delta)
        velocity.z = move_toward(velocity.z, 0.0, speed * 5.0 * delta)
    move_and_slide()

func look_delta(relative: Vector2) -> void:
    rotate_y(-relative.x * MOUSE_SENSITIVITY)
    pitch = clampf(pitch - relative.y * MOUSE_SENSITIVITY, deg_to_rad(-80), deg_to_rad(80))
    camera.rotation.x = pitch
'''
(root / "scripts" / "player.gd").write_text(player_gd)

readme = """# Simulator Mercon 3D Indonesia — Godot 4.x

## Isi project
- Lingkungan kampung 3D dibuat secara prosedural dari mesh sederhana.
- Kamera first-person dan gerak FPS.
- Input keyboard/mouse untuk PC.
- Kontrol sentuh: area kiri untuk gerak, geser area kanan untuk melihat, tombol UI untuk aksi.
- Toko, uang virtual, inventaris, item fiktif.
- Efek partikel dan cahaya virtual.
- NPC dekoratif dan siklus siang/malam sederhana.

## Cara membuka
1. Install Godot Engine 4.x.
2. Ekstrak ZIP ini.
3. Buka Godot Project Manager, pilih Import.
4. Pilih file `project.godot` di folder hasil ekstrak.
5. Tekan Import & Edit, lalu tekan F6 atau tombol Play.

## Kontrol PC
- WASD: berjalan.
- Mouse: melihat.
- Shift: sprint.
- Space: lompat.
- Tombol UI: ganti item, toko, gunakan.

## Kontrol Android
- Joystick virtual: sentuh dan geser bagian kiri layar.
- Lihat: geser bagian kanan layar (hindari area tombol bawah kanan).
- Tombol di layar: GUNAKAN, LOMPAT, SPRINT, TOKO, GANTI ITEM.

## Export APK
1. Di Godot, buka Editor > Manage Export Templates dan install template yang cocok dengan versi Godot.
2. Install Android Studio / Android SDK dan Java JDK sesuai dokumentasi Godot.
3. Buka Editor > Editor Settings > Export > Android, isi lokasi Android SDK dan JDK.
4. Buka Project > Export, klik Add... > Android.
5. Atur package/unique name, misalnya `com.ceritasifer.simulatormercon3d`.
6. Untuk uji coba, pilih debug keystore/debug build.
7. Klik Export Project, simpan sebagai `SimulatorMercon3D.apk`.
8. Pindahkan APK ke HP Android dan install. Jika Android meminta izin, izinkan instalasi dari sumber tersebut.

## Catatan pengembangan
Ini adalah fondasi game yang dapat dijalankan dan dikembangkan, bukan game final dengan aset fotorealistis. Model rumah, pohon, NPC, dan jalan masih berupa mesh sederhana. Untuk kualitas produksi, ganti mesh dengan model 3D buatan sendiri/berlisensi, tambahkan tekstur PBR, animasi NPC, audio original, optimasi LOD, dan uji pada perangkat Android target.

Seluruh item dan efek hanya fiksi digital. Tidak ada simulasi bahan, komposisi, atau perakitan mercon sungguhan.
"""
(root / "README.md").write_text(readme)

zip_path = Path("/mnt/data/Simulator_Mercon_3D_Godot_Project.zip")
with zipfile.ZipFile(zip_path, "w", zipfile.ZIP_DEFLATED) as z:
    for p in root.rglob("*"):
        z.write(p, p.relative_to(root.parent))
print(f"Project dibuat: {zip_path}")
print("File:", [str(p.relative_to(root)) for p in root.rglob("*") if p.is_file()])
