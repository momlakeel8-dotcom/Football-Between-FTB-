extends Node3D
# FTB: procedural football demo, no external models required.
const HALF_X = 50.0
const HALF_Z = 31.0
const GOAL_W = 7.32
const MATCH_LENGTH = 180.0
var pitch: Node3D
var players: Array[Dictionary] = []
var ball: MeshInstance3D
var ball_pos := Vector3(0, 0.44, 0)
var ball_vel := Vector3.ZERO
var ball_owner := -1
var selected := 0
var score := [0, 0]
var remaining := MATCH_LENGTH
var running := false
var english := false
var home_name := "القاسم"
var away_name := "مدريد"
var home_color := Color("#19b580")
var away_color := Color("#f0f3fa")
var camera: Camera3D
var selection_ring: MeshInstance3D
var hud: Control
var menu: Control
var scoreboard: Label
var banner: Label
var joystick: Control
var knob: Panel
var touch_dir := Vector2.ZERO
var joy_id := -1
var sprint_ids: Array[int] = []
var action_buttons: Dictionary = {}
var goal_pause := 0.0
var notice_time := 0.0
var cooldown := 0.0
var ai_cooldown := 0.0
var shake := 0.0
var rng := RandomNumberGenerator.new()
var sound: AudioStreamPlayer
var crowd: AudioStreamPlayer
var effects: Dictionary = {}
var menu_title: Label
var mode_label: Label
var home_pick: OptionButton
var away_pick: OptionButton
var lang_button: Button
var play_button: Button
var help_label: Label
var teams := [
	["القاسم", "Al Qasim", Color("#19b580")],
	["الزوراء", "Al Zawraa", Color("#eeeeee")],
	["الشرطة", "Al Shorta", Color("#794dcc")],
	["مدريد", "Madrid", Color("#f0f3fa")],
	["برشلونة", "Barcelona", Color("#315bb7")],
	["ليفربول", "Liverpool", Color("#d53542")],
	["العراق", "Iraq", Color("#118b50")],
	["البرازيل", "Brazil", Color("#f5cd32")]
]

func tr2(ar: String, en: String) -> String:
	return en if english else ar

func mat(c: Color, roughness: float = 0.8) -> StandardMaterial3D:
	var m := StandardMaterial3D.new()
	m.albedo_color = c
	m.roughness = roughness
	return m

func box(parent: Node3D, pos: Vector3, size: Vector3, m: Material) -> MeshInstance3D:
	var node := MeshInstance3D.new()
	var mesh := BoxMesh.new()
	mesh.size = size
	node.mesh = mesh
	node.material_override = m
	parent.add_child(node)
	node.position = pos
	return node

func sphere(parent: Node3D, pos: Vector3, size: Vector3, m: Material) -> MeshInstance3D:
	var n := MeshInstance3D.new()
	var s := SphereMesh.new()
	s.radial_segments = 12
	s.rings = 6
	n.mesh = s
	n.material_override = m
	parent.add_child(n)
	n.position = pos
	n.scale = size
	return n

func line3(a: Vector3, b: Vector3, width: float, m: Material, parent: Node3D) -> void:
	var n := box(parent, (a+b)*0.5, Vector3((a-b).length(), 0.035, width), m)
	n.rotation.y = -atan2(b.z-a.z, b.x-a.x)

func frame(x1: float,x2: float,z1: float,z2: float,m: Material) -> void:
	line3(Vector3(x1,0.04,z1),Vector3(x2,0.04,z1),0.14,m,pitch)
	line3(Vector3(x2,0.04,z1),Vector3(x2,0.04,z2),0.14,m,pitch)
	line3(Vector3(x2,0.04,z2),Vector3(x1,0.04,z2),0.14,m,pitch)
	line3(Vector3(x1,0.04,z2),Vector3(x1,0.04,z1),0.14,m,pitch)

func ring(parent: Node3D, center: Vector3, radius: float, color: Material, width: float) -> void:
	var mesh := TorusMesh.new()
	mesh.inner_radius = radius-width*0.5
	mesh.outer_radius = radius+width*0.5
	mesh.rings = 48
	mesh.ring_segments = 8
	var n := MeshInstance3D.new()
	n.mesh = mesh
	n.material_override = color
	parent.add_child(n)
	n.position = center
	n.scale.y = 0.22

func _ready() -> void:
	# Works in a blank Node3D scene with no external resources.
	get_window().content_scale_size = Vector2i(1280, 720)
	get_window().content_scale_mode = Window.CONTENT_SCALE_MODE_CANVAS_ITEMS
	get_window().content_scale_aspect = Window.CONTENT_SCALE_ASPECT_KEEP
	Input.emulate_mouse_from_touch = false
	rng.seed = 2206
	_setup_world()
	_build_pitch()
	_build_players()
	_build_ui()
	sound = AudioStreamPlayer.new()
	add_child(sound)
	crowd = AudioStreamPlayer.new()
	var loop_audio := _make_audio("crowd", 4.0)
	effects = {"goal": _make_audio("goal", 2.6), "kick": _make_audio("kick", 0.16), "whistle": _make_audio("whistle", 0.5)}
	loop_audio.loop_mode = AudioStreamWAV.LOOP_FORWARD
	crowd.stream = loop_audio
	crowd.volume_db = -16
	add_child(crowd)
	_reset_positions(0)
	if "--smoke-test" in OS.get_cmdline_user_args():
		_smoke_test.call_deferred()

func _setup_world() -> void:
	var world := WorldEnvironment.new()
	var env := Environment.new()
	env.background_mode = Environment.BG_COLOR
	env.background_color = Color("#152433")
	env.ambient_light_source = Environment.AMBIENT_SOURCE_COLOR
	env.ambient_light_color = Color("#d5e7ff")
	env.ambient_light_energy = 0.85
	world.environment = env
	add_child(world)
	var light := DirectionalLight3D.new()
	light.rotation_degrees = Vector3(-58,-28,0)
	light.light_energy = 1.35
	light.shadow_enabled = true
	add_child(light)
	camera = Camera3D.new()
	add_child(camera)
	camera.projection = Camera3D.PROJECTION_ORTHOGONAL
	camera.keep_aspect = Camera3D.KEEP_WIDTH
	camera.size = 128
	camera.position = Vector3(0,72,66)
	camera.look_at(Vector3(0,0,0))
	camera.current = true
	pitch = Node3D.new()
	pitch.name = "Stadium"
	add_child(pitch)

func _build_pitch() -> void:
	var grass1 := mat(Color("#32844c"))
	var grass2 := mat(Color("#3d9654"))
	var white := mat(Color("#eef8e8"))
	var concrete := mat(Color("#354857"))
	var dark := mat(Color("#182937"))
	box(pitch,Vector3(0,-0.42,0),Vector3(140,0.7,98),dark)
	for i in range(10):
		box(pitch,Vector3(-45+i*10,-0.12,0),Vector3(10,0.23,62),grass1 if i%2==0 else grass2)
	frame(-50,50,-31,31,white)
	line3(Vector3(0,0.04,-31),Vector3(0,0.04,31),0.14,white,pitch)
	ring(pitch,Vector3(0,0.05,0),9.15,white,0.14)
	box(pitch,Vector3(0,0.045,0),Vector3(0.28,0.03,0.28),white)
	for side in [-1,1]:
		frame(minf(side*50,side*33.5),maxf(side*50,side*33.5),-20.16,20.16,white)
		frame(minf(side*50,side*44.5),maxf(side*50,side*44.5),-9.16,9.16,white)
		box(pitch,Vector3(side*39,0.045,0),Vector3(0.26,0.03,0.26),white)
		_build_goal(side,white)
	# Tiered stands, individual colored crowd dots drawn using MultiMesh.
	var seat_mats := [mat(Color("#aed1d4")),mat(Color("#e9dfb5")),mat(Color("#36a680")),mat(Color("#677eaa")),mat(Color("#d57864"))]
	for side in [-1,1]:
		for tier in range(5):
			var h := 1.2+tier*1.12
			var z: float = side*(36+tier*2.05)
			box(pitch,Vector3(0,h*0.5,z),Vector3(116,h,2.05),concrete)
			_crowd_row(Vector3(-56,h+0.3,z),112,Vector3(1,0,0),seat_mats)
			var x: float = side*(56+tier*2)
			box(pitch,Vector3(x,h*0.5,0),Vector3(2,h,68),concrete)
			_crowd_row(Vector3(x,h+0.3,-33),66,Vector3(0,0,1),seat_mats)
		for i in range(12):
			var ad := box(pitch,Vector3(-46+i*8.4,0.75,side*33.5),Vector3(8.1,1.2,0.3),mat(Color("#145b56") if i%2==0 else Color("#26354d")))
			var label := Label3D.new()
			label.text = ["FTB","MATCHDAY","PLAY FOOTBALL"][i%3]
			label.font_size = 48
			label.pixel_size = 0.025
			label.modulate = Color("#d8fff3")
			ad.add_child(label)
			label.position.z = -side*0.17
			label.rotation.y = PI if side==1 else 0.0
		for x in [-54,54]:
			box(pitch,Vector3(x,6,side*44),Vector3(0.45,12,0.45),concrete)
			box(pitch,Vector3(x,12,side*44),Vector3(5,1.2,0.6),mat(Color("#e6f7ff")))
	ball = sphere(self,ball_pos,Vector3(0.9,0.9,0.9),mat(Color("#fbf9eb"),0.35))
	# Black panels make rotation easier to read.
	var black := mat(Color("#25303b"))
	for offset in [Vector3(0,0.46,0),Vector3(0.46,0,0),Vector3(-0.46,0,0),Vector3(0,0,0.46),Vector3(0,0,-0.46)]:
		sphere(ball,offset,Vector3(0.22,0.22,0.22),black)

func _crowd_row(start: Vector3, count: int, step: Vector3, materials: Array) -> void:
	for k in range(materials.size()):
		var mm := MultiMesh.new()
		mm.transform_format = MultiMesh.TRANSFORM_3D
		var mesh := CapsuleMesh.new()
		mesh.radius = 0.25
		mesh.height = 0.8
		mesh.radial_segments = 6
		mesh.rings = 2
		mm.mesh = mesh
		var spots: Array[Vector3] = []
		for i in range(k,count,materials.size()):
			spots.append(start+step*i+Vector3(0,rng.randf_range(-0.08,0.16),0))
		mm.instance_count = spots.size()
		for i in range(spots.size()):
			mm.set_instance_transform(i,Transform3D(Basis.IDENTITY,spots[i]))
		var inst := MultiMeshInstance3D.new()
		inst.multimesh = mm
		inst.material_override = materials[k]
		inst.cast_shadow = GeometryInstance3D.SHADOW_CASTING_SETTING_OFF
		pitch.add_child(inst)

func _build_goal(side: int, white: Material) -> void:
	var x: float = side*HALF_X
	var back := x+side*2.5
	for z in [-GOAL_W/2,GOAL_W/2]:
		box(pitch,Vector3(x,1.22,z),Vector3(0.14,2.44,0.14),white)
		box(pitch,Vector3(back,1.22,z),Vector3(0.09,2.44,0.09),white)
		box(pitch,Vector3((x+back)/2,2.44,z),Vector3(2.5,0.09,0.09),white)
	box(pitch,Vector3(x,2.44,0),Vector3(0.14,0.14,GOAL_W+0.14),white)
	var net := mat(Color("#b9c9c9"))
	for i in range(19):
		box(pitch,Vector3(back,1.22,-GOAL_W/2+i*GOAL_W/18),Vector3(0.025,2.44,0.025),net)
	for j in range(7):
		box(pitch,Vector3(back,j*2.44/6,0),Vector3(0.025,0.025,GOAL_W),net)
		for z in [-GOAL_W/2,GOAL_W/2]:
			box(pitch,Vector3((x+back)/2,j*2.44/6,z),Vector3(2.5,0.025,0.025),net)
	for i in range(19):
		box(pitch,Vector3((x+back)/2,2.44,-GOAL_W/2+i*GOAL_W/18),Vector3(2.5,0.025,0.025),net)

func _build_players() -> void:
	var formation := [Vector2(-45,0),Vector2(-32,-23),Vector2(-34,-8),Vector2(-34,8),Vector2(-32,23),Vector2(-15,-18),Vector2(-17,0),Vector2(-15,18),Vector2(-4,-20),Vector2(-2,0),Vector2(-4,20)]
	for team in range(2):
		for i in range(11):
			var root := Node3D.new()
			add_child(root)
			var kit := mat(home_color if team==0 else away_color)
			var skin := mat([Color("#c38760"),Color("#e4b797"),Color("#8b503a"),Color("#f2c7aa")][(i+team)%4])
			var shorts := mat(Color("#172a36") if team==0 else Color("#e8edf2"))
			if i==0:
				kit.albedo_color = Color("#f5a92c") if team==0 else Color("#ca64bc")
			var torso := box(root,Vector3(0,1.33,0),Vector3(0.62,0.66,0.37),kit)
			sphere(root,Vector3(0,1.88,0),Vector3(0.40,0.48,0.40),skin)
			sphere(root,Vector3(0,2.00,-0.045),Vector3(0.41,0.28,0.39),mat(Color("#2b2525")))
			box(root,Vector3(0,0.91,0),Vector3(0.57,0.31,0.35),shorts)
			var limbs: Array[Node3D] = []
			for s in [-1,1]:
				var leg := Node3D.new()
				root.add_child(leg)
				leg.position = Vector3(s*0.16,0.79,0)
				box(leg,Vector3(0,-0.20,0),Vector3(0.24,0.39,0.25),skin)
				box(leg,Vector3(0,-0.49,0),Vector3(0.21,0.28,0.23),kit)
				box(leg,Vector3(0,-0.65,0.08),Vector3(0.25,0.16,0.43),mat(Color("#202733")))
				limbs.append(leg)
				var arm := Node3D.new()
				root.add_child(arm)
				arm.position = Vector3(s*0.39,1.55,0)
				box(arm,Vector3(0,-0.14,0),Vector3(0.22,0.28,0.23),kit)
				box(arm,Vector3(0,-0.38,0),Vector3(0.18,0.25,0.18),skin)
				arm.rotation.z = s*0.16
				limbs.append(arm)
			var num := Label3D.new()
			num.text = str(i+1)
			num.font_size = 24
			num.pixel_size = 0.012
			num.position = Vector3(0,1.36,-0.196)
			num.rotation.y = PI
			num.modulate = Color("#122531") if team==1 else Color.WHITE
			torso.get_parent().add_child(num)
			var f: Vector2 = formation[i]
			var base := Vector3(f.x*(1 if team==0 else -1),0,f.y)
			root.position = base
			players.append({"node":root,"team":team,"base":base,"keeper":i==0,"kit":kit,"limbs":limbs,"vel":Vector3.ZERO,"phase":rng.randf()*TAU})
	selection_ring = MeshInstance3D.new()
	var torus := TorusMesh.new()
	torus.inner_radius=0.72
	torus.outer_radius=0.9
	selection_ring.mesh=torus
	selection_ring.material_override=mat(Color("#56eaf8"))
	add_child(selection_ring)

func _reset_positions(team: int) -> void:
	for p in players:
		p.node.position = p.base
		p.node.rotation.y = PI/2 if p.team==0 else -PI/2
		p.vel = Vector3.ZERO
		for limb in p.limbs:
			limb.rotation.x=0
	ball_pos=Vector3(0,0.44,0)
	ball_vel=Vector3.ZERO
	ball.position=ball_pos
	ball_owner=9 if team==0 else 20
	selected=9
	players[ball_owner].node.position=Vector3(-0.8 if team==0 else 0.8,0,0)
	cooldown=0.3
	ai_cooldown=1.0

func _style(bg: Color, radius: int=12) -> StyleBoxFlat:
	var s:=StyleBoxFlat.new()
	s.bg_color=bg
	s.set_corner_radius_all(radius)
	s.content_margin_left=16
	s.content_margin_right=16
	s.content_margin_top=8
	s.content_margin_bottom=8
	return s

func _button(parent: Control, title: String, pos: Vector2, sz: Vector2) -> Button:
	var b:=Button.new()
	b.text=title
	b.focus_mode=Control.FOCUS_NONE
	b.position=pos
	b.size=sz
	b.add_theme_font_size_override("font_size",24)
	b.add_theme_stylebox_override("normal",_style(Color("#26384b")))
	b.add_theme_stylebox_override("hover",_style(Color("#345971")))
	b.add_theme_stylebox_override("pressed",_style(Color("#168e76")))
	parent.add_child(b)
	return b

func _label(parent: Control, title: String, pos: Vector2, sz: Vector2, fs: int) -> Label:
	var l:=Label.new()
	l.text=title
	l.position=pos
	l.size=sz
	l.horizontal_alignment=HORIZONTAL_ALIGNMENT_CENTER
	l.vertical_alignment=VERTICAL_ALIGNMENT_CENTER
	l.add_theme_font_size_override("font_size",fs)
	l.add_theme_color_override("font_shadow_color",Color.BLACK)
	l.add_theme_constant_override("shadow_offset_x",2)
	l.add_theme_constant_override("shadow_offset_y",2)
	parent.add_child(l)
	return l

func _build_ui() -> void:
	var layer:=CanvasLayer.new()
	add_child(layer)
	hud=Control.new()
	var ui_theme:=Theme.new()
	ui_theme.default_font=ThemeDB.fallback_font
	hud.theme=ui_theme
	hud.set_anchors_and_offsets_preset(Control.PRESET_FULL_RECT)
	hud.mouse_filter=Control.MOUSE_FILTER_IGNORE
	layer.add_child(hud)
	var score_bg:=Panel.new()
	score_bg.position=Vector2(360,18)
	score_bg.size=Vector2(560,70)
	score_bg.add_theme_stylebox_override("panel",_style(Color("#162635ee")))
	hud.add_child(score_bg)
	scoreboard=_label(hud,"",Vector2(360,18),Vector2(560,70),26)
	banner=_label(hud,"",Vector2(290,100),Vector2(700,60),34)
	var quit:=_button(hud,"☰",Vector2(22,18),Vector2(72,58))
	quit.pressed.connect(_show_menu)
	action_buttons["menu"]=quit
	joystick=Panel.new()
	joystick.position=Vector2(65,480)
	joystick.size=Vector2(185,185)
	joystick.add_theme_stylebox_override("panel",_style(Color(0.04,0.10,0.15,0.65),100))
	hud.add_child(joystick)
	knob=Panel.new()
	knob.position=Vector2(58,58)
	knob.size=Vector2(69,69)
	knob.add_theme_stylebox_override("panel",_style(Color(0.79,0.93,0.93,0.75),100))
	joystick.add_child(knob)
	var definitions:=[["shoot","تسديد",Vector2(1100,470)],["pass","تمرير",Vector2(970,560)],["skill","مهارة",Vector2(1100,590)],["sprint","ركض",Vector2(970,440)],["switch","تبديل",Vector2(835,575)]]
	for d in definitions:
		var b:=_button(hud,d[1],d[2],Vector2(118,78))
		action_buttons[d[0]]=b
		var act: String=d[0]
		if act=="sprint":
			b.button_down.connect(func(): sprint_ids.append(-2))
			b.button_up.connect(func(): sprint_ids.erase(-2))
		else:
			b.pressed.connect(func(): _action(act))
	menu=Control.new()
	menu.theme=ui_theme
	menu.set_anchors_and_offsets_preset(Control.PRESET_FULL_RECT)
	layer.add_child(menu)
	var shade:=ColorRect.new()
	shade.color=Color(0.02,0.05,0.09,0.85)
	shade.size=Vector2(1280,720)
	menu.add_child(shade)
	menu_title=_label(menu,"FTB",Vector2(100,70),Vector2(1080,125),110)
	menu_title.add_theme_color_override("font_color",Color("#6df4ba"))
	_label(menu,"FOOTBALL BETWEEN",Vector2(100,185),Vector2(1080,50),27)
	mode_label=_label(menu,"مباراة سريعة • لاعب ضد الكمبيوتر",Vector2(100,240),Vector2(1080,45),28)
	home_pick=OptionButton.new()
	away_pick=OptionButton.new()
	for i in range(2):
		var opt:=home_pick if i==0 else away_pick
		menu.add_child(opt)
		opt.position=Vector2(290+i*410,325)
		opt.size=Vector2(300,70)
		opt.add_theme_font_size_override("font_size",24)
	lang_button=_button(menu,"English",Vector2(1070,24),Vector2(180,64))
	lang_button.pressed.connect(func(): english=not english; _update_language())
	play_button=_button(menu,"ابدأ المباراة",Vector2(440,435),Vector2(400,85))
	play_button.add_theme_stylebox_override("normal",_style(Color("#087b5c")))
	play_button.pressed.connect(_start_match)
	help_label=_label(menu,"",Vector2(100,550),Vector2(1080,105),22)
	_update_language()
	home_pick.select(0)
	away_pick.select(3)
	hud.hide()

func _update_language() -> void:
	var h:=maxi(home_pick.selected,0)
	var a:=maxi(away_pick.selected,3 if away_pick.item_count==0 else 0)
	home_pick.clear()
	away_pick.clear()
	for t in teams:
		home_pick.add_item(t[1] if english else t[0])
		away_pick.add_item(t[1] if english else t[0])
	home_pick.select(h)
	away_pick.select(a)
	lang_button.text=tr2("English","العربية")
	mode_label.text=tr2("مباراة سريعة • لاعب ضد الكمبيوتر","QUICK MATCH • VS CPU")
	play_button.text=tr2("ابدأ المباراة","KICK OFF")
	help_label.text=tr2("اختر فريقك يساراً والخصم يميناً\nالكمبيوتر: الأسهم / WASD • مسافة تسديد • E تمرير • Q مهارة • Tab تبديل","Choose your team on the left, opponent on the right\nPC: arrows / WASD • Space shoot • E pass • Q skill • Tab switch")
	for key in ["shoot","pass","skill","sprint","switch"]:
		action_buttons[key].text={"shoot":tr2("تسديد","SHOOT"),"pass":tr2("تمرير","PASS"),"skill":tr2("مهارة","SKILL"),"sprint":tr2("ركض","RUN"),"switch":tr2("تبديل","SWITCH")}[key]

func _start_match() -> void:
	var h: Array=teams[home_pick.selected]
	var a: Array=teams[away_pick.selected]
	home_name=h[1] if english else h[0]
	away_name=a[1] if english else a[0]
	home_color=h[2]
	away_color=a[2]
	if home_color.is_equal_approx(away_color):
		away_color=Color("#df534a")
	for p in players:
		if not p.keeper:
			p.kit.albedo_color=home_color if p.team==0 else away_color
	score=[0,0]
	remaining=MATCH_LENGTH
	goal_pause=0
	notice_time=0
	_reset_positions(0)
	menu.hide()
	hud.show()
	running=true
	if DisplayServer.get_name()!="headless":
		crowd.play()
	_effect("whistle")
	_notice(tr2("انطلاق المباراة","KICK OFF"),1.6)

func _show_menu() -> void:
	running=false
	crowd.stop()
	hud.hide()
	menu.show()
	joy_id=-1
	touch_dir=Vector2.ZERO
	sprint_ids.clear()
	knob.position=Vector2(58,58)

func _input(event: InputEvent) -> void:
	if event is InputEventScreenTouch:
		var pos: Vector2=event.position
		if running:
			if event.pressed:
				if joystick.get_global_rect().grow(20).has_point(pos):
					joy_id=event.index
					_set_joy(pos)
				else:
					for key in action_buttons.keys():
						if action_buttons[key].get_global_rect().has_point(pos):
							if key=="menu":
								_show_menu()
							elif key=="sprint":
								sprint_ids.append(event.index)
							else:
								_action(key)
							get_viewport().set_input_as_handled()
							break
			else:
				if event.index==joy_id:
					joy_id=-1
					touch_dir=Vector2.ZERO
					knob.position=Vector2(58,58)
				sprint_ids.erase(event.index)
		elif not event.pressed:
			# Touch menu widgets through an explicit mouse click, without duplicating gameplay touch events.
			var down:=InputEventMouseButton.new()
			down.button_index=MOUSE_BUTTON_LEFT
			down.position=pos
			down.pressed=true
			Input.parse_input_event(down)
			var up:=down.duplicate() as InputEventMouseButton
			up.pressed=false
			Input.parse_input_event(up)
	elif event is InputEventScreenDrag and event.index==joy_id:
		_set_joy(event.position)
	elif event is InputEventKey and event.pressed and not event.echo and hud.visible:
		match event.keycode:
			KEY_SPACE: _action("shoot")
			KEY_E: _action("pass")
			KEY_Q: _action("skill")
			KEY_TAB: _action("switch")
			KEY_ESCAPE: _show_menu()

func _set_joy(pos: Vector2) -> void:
	touch_dir=((pos-joystick.position-Vector2(92.5,92.5))/65.0).limit_length(1.0)
	knob.position=Vector2(58,58)+touch_dir*55

func _effect(name: String) -> void:
	if sound==null or DisplayServer.get_name()=="headless": return
	sound.stop()
	match name:
		"goal": sound.stream=effects["goal"]
		"kick": sound.stream=effects["kick"]
		_: sound.stream=effects["whistle"]
	sound.play()

func _notice(message: String, duration: float) -> void:
	banner.text=message
	notice_time=duration

func _nearest(team: int, exclude_keeper: bool=true) -> int:
	var best:=-1
	var dist:=INF
	for i in range(players.size()):
		var p:=players[i]
		if p.team!=team or (exclude_keeper and p.keeper): continue
		var d: float=p.node.position.distance_squared_to(ball_pos)
		if d<dist:
			dist=d
			best=i
	return best

func _action(key: String) -> void:
	if not running or goal_pause>0: return
	if key=="switch":
		selected=_nearest(0)
		return
	if ball_owner!=selected:
		# On defense, press pass or shoot to close down the ball.
		selected=_nearest(0)
		if players[selected].node.position.distance_to(ball_pos)<1.7 and ball_pos.y<1.6:
			ball_owner=selected
		else: return
	if cooldown>0: return
	var p: Dictionary=players[selected]
	if key=="shoot":
		var target:=Vector3(HALF_X+1,0.5,clampf(-touch_dir.y*2.4,-2.5,2.5))
		_kick(target,27.0,3.2)
	elif key=="pass":
		var best:=-1
		var best_value:=-INF
		for i in range(1,11):
			if i==selected: continue
			var delta: Vector3=players[i].node.position-p.node.position
			var d:=delta.length()
			var value:=delta.x*0.65-d*0.75
			if d>3 and value>best_value:
				best_value=value
				best=i
		if best>=0:
			var target: Vector3=players[best].node.position
			_kick(target,clampf(ball_pos.distance_to(target)*1.8,11,23),0.6)
			selected=best
	elif key=="skill":
		var dir: Vector3=p.node.transform.basis.z
		_kick(ball_pos+dir*8,9.0,8.5)
		_notice(tr2("قوس قزح!","RAINBOW FLICK!"),1.1)

func _kick(target: Vector3, force: float, lift: float) -> void:
	var d:=target-ball_pos
	d.y=0
	ball_vel=d.normalized()*force+Vector3.UP*lift
	ball_owner=-1
	cooldown=0.23
	_effect("kick")

func _physics_process(dt: float) -> void:
	if not running: return
	notice_time=maxf(0,notice_time-dt)
	if notice_time==0: banner.text=""
	shake=maxf(0,shake-dt)
	camera.position.x=sin(Time.get_ticks_msec()*0.045)*shake*0.8
	if goal_pause>0:
		goal_pause-=dt
		if goal_pause<=0: _reset_positions(1 if ball_pos.x>0 else 0)
		return
	remaining=maxf(0,remaining-dt)
	_update_score()
	if remaining<=0:
		_notice(tr2("نهاية المباراة","FULL TIME"),99)
		running=false
		crowd.stop()
		_effect("whistle")
		return
	cooldown=maxf(0,cooldown-dt)
	ai_cooldown=maxf(0,ai_cooldown-dt)
	var dir:=touch_dir
	if Input.is_physical_key_pressed(KEY_A) or Input.is_physical_key_pressed(KEY_LEFT): dir.x-=1
	if Input.is_physical_key_pressed(KEY_D) or Input.is_physical_key_pressed(KEY_RIGHT): dir.x+=1
	if Input.is_physical_key_pressed(KEY_W) or Input.is_physical_key_pressed(KEY_UP): dir.y-=1
	if Input.is_physical_key_pressed(KEY_S) or Input.is_physical_key_pressed(KEY_DOWN): dir.y+=1
	dir=dir.limit_length(1)
	var chase:=_nearest(1)
	var ally_chase:=_nearest(0)
	for i in range(players.size()):
		var p: Dictionary=players[i]
		var n: Node3D=p.node
		var desired:=Vector3.ZERO
		var speed:=6.2
		if i==selected:
			desired=Vector3(dir.x,0,dir.y)
			speed=9.1 if Input.is_physical_key_pressed(KEY_SHIFT) or not sprint_ids.is_empty() else 6.9
		else:
			var target: Vector3=p.base
			var side: float=1.0 if p.team==0 else -1.0
			if p.keeper:
				target.z=clampf(ball_pos.z*0.32,-3.1,3.1)
				if absf(ball_pos.x)>36 and signf(ball_pos.x)==-side:
					target.x=-side*44
				speed=5.8
			elif i==ball_owner and p.team==1:
				target=Vector3(-48,0,0)
				speed=6.1
			elif i==chase and ball_owner<11:
				target=ball_pos
				speed=6.8
			elif i==ally_chase and ball_owner<0:
				target=ball_pos
			else:
				target.x+=clampf(ball_pos.x*0.23,-10,10)
				target.z+=clampf(ball_pos.z*0.10,-4,4)
			target.y=0
			var delta: Vector3=target-n.position
			if delta.length()>0.5: desired=delta.normalized()
		var v: Vector3=p.vel
		v=v.move_toward(desired*speed,dt*21)
		p.vel=v
		n.position+=v*dt
		n.position.x=clampf(n.position.x,-49,49)
		n.position.z=clampf(n.position.z,-30.5,30.5)
		if v.length()>0.25:
			var yaw:=atan2(v.x,v.z)
			n.rotation.y=lerp_angle(n.rotation.y,yaw,minf(1,dt*11))
		p.phase+=dt*(5+v.length()*1.5)
		for j in range(4):
			var limb: Node3D=p.limbs[j]
			limb.rotation.x=sin(p.phase+(PI if j>=2 else 0)+(PI if j%2==1 else 0))*minf(v.length()/7,1)*0.7
	selection_ring.position=players[selected].node.position+Vector3(0,0.05,0)
	_step_ball(dt)
	if ball_owner>=11 and ai_cooldown<=0:
		var pos: Vector3=players[ball_owner].node.position
		if pos.x<-24:
			_kick(Vector3(-51,0,rng.randf_range(-2.9,2.9)),24,2.1)
			ai_cooldown=2.6
		elif players[ball_owner].keeper or rng.randf()<0.33:
			var receiver:=mini(ball_owner+3,21)
			if ball_owner==21: receiver=17
			_kick(players[receiver].node.position,20,0.8)
			ai_cooldown=2.4

func _step_ball(dt: float) -> void:
	if ball_owner>=0:
		var n: Node3D=players[ball_owner].node
		var target:=n.position+n.transform.basis.z*0.78+Vector3.UP*0.44
		ball_pos=ball_pos.lerp(target,minf(1,dt*22))
		if cooldown<=0:
			var opp:=_nearest(1 if ball_owner<11 else 0,false)
			if players[opp].node.position.distance_to(ball_pos)<0.94:
				ball_owner=opp
				cooldown=0.55
				if ball_owner<11: selected=ball_owner
	else:
		ball_vel.y-=9.8*dt
		ball_pos+=ball_vel*dt
		if ball_pos.y<0.44:
			ball_pos.y=0.44
			ball_vel.y=absf(ball_vel.y)*0.35 if ball_vel.y<-1.7 else 0.0
			ball_vel.x*=exp(-0.82*dt)
			ball_vel.z*=exp(-0.82*dt)
		if absf(ball_pos.x)>HALF_X and absf(ball_pos.z)<GOAL_W/2 and ball_pos.y<2.44:
			_goal(0 if ball_pos.x>0 else 1)
			return
		if absf(ball_pos.x)>HALF_X or absf(ball_pos.z)>HALF_Z:
			ball_pos.x=clampf(ball_pos.x,-HALF_X+0.5,HALF_X-0.5)
			ball_pos.z=clampf(ball_pos.z,-HALF_Z+0.5,HALF_Z-0.5)
			if absf(ball_pos.x)>HALF_X-1: ball_vel.x*=-0.4
			if absf(ball_pos.z)>HALF_Z-1: ball_vel.z*=-0.4
		if cooldown<=0 and ball_pos.y<1.2:
			var near_home:=_nearest(0,false)
			var near_away:=_nearest(1,false)
			var h: float=players[near_home].node.position.distance_to(ball_pos)
			var a: float=players[near_away].node.position.distance_to(ball_pos)
			var best:=near_home if h<a else near_away
			var catch_radius:=1.05 if ball_vel.length()<17 else 0.63
			if players[best].keeper: catch_radius=1.5
			if minf(h,a)<catch_radius:
				ball_owner=best
				ball_vel=Vector3.ZERO
				cooldown=0.35
				if ball_owner<11: selected=ball_owner
	ball.position=ball_pos
	ball.rotate_x(ball_vel.z*dt)
	ball.rotate_z(-ball_vel.x*dt)

func _goal(team: int) -> void:
	score[team]+=1
	ball_owner=-1
	ball_vel=Vector3.ZERO
	ball.position=ball_pos
	goal_pause=2.5
	shake=2.5
	_update_score()
	_notice(tr2("هــــدف! ","GOAL! ")+(home_name if team==0 else away_name),2.5)
	_effect("goal")

func _update_score() -> void:
	var minute:=int((1.0-remaining/MATCH_LENGTH)*90)
	scoreboard.text="%s   %d : %d   %s   •   %02d′" % [home_name,score[0],score[1],away_name,minute]

func _smoke_test() -> void:
	_start_match()
	assert(players.size()==22)
	assert(running and ball_owner==9)
	cooldown=0
	_action("pass")
	assert(ball_owner==-1 and ball_vel.length()>1)
	_reset_positions(0)
	cooldown=0
	_action("skill")
	assert(ball_vel.y>5)
	_reset_positions(0)
	cooldown=0
	_action("shoot")
	assert(ball_owner==-1 and ball_vel.x>0)
	ball_pos=Vector3(50.3,0.5,0)
	ball_vel=Vector3.ZERO
	cooldown=1
	_step_ball(0.001)
	assert(score[0]==1)
	_reset_positions(0)
	goal_pause=0
	var start: Vector3=players[selected].node.position
	_set_joy(joystick.position+Vector2(155,92.5))
	for frame in range(30):
		_physics_process(1.0/60.0)
	assert(players[selected].node.position.x>start.x+1.0)
	touch_dir=Vector2.ZERO
	for frame in range(300):
		_physics_process(1.0/60.0)
	assert(remaining<MATCH_LENGTH)
	_show_menu()
	assert(not running)
	print("FTB_SMOKE_OK: 22 players, start, pass, skill, shot, goal, menu")
	get_tree().quit()

# Original synthesized sound effects; no imported audio files required.
func _make_audio(kind: String, duration: float) -> AudioStreamWAV:
	var rate := 22050
	var count := int(duration * rate)
	var data := PackedByteArray()
	data.resize(count * 2)
	var random := RandomNumberGenerator.new()
	random.seed = 813
	var noise := 0.0
	for i in range(count):
		var t := float(i) / rate
		var sample := 0.0
		noise = noise * 0.91 + random.randf_range(-1.0, 1.0) * 0.09
		match kind:
			"kick":
				sample = (noise + sin(TAU * (100.0*t - 180.0*t*t))) * 0.5 * exp(-t*30.0)
			"whistle":
				sample = (sin(TAU*1900.0*t) + 0.25*sin(TAU*2450.0*t)) * 0.35 * minf(1.0, minf(t*35.0, (duration-t)*20.0))
			"goal":
				sample = noise * 3.5 * minf(1.0, minf(t*12.0, (duration-t)*1.6))
			_:
				sample = noise * 1.5 * (0.7 + 0.3*pow(sin(t*1.4), 2))
		data.encode_s16(i*2, int(clampf(sample,-1.0,1.0)*32767.0))
	var audio := AudioStreamWAV.new()
	audio.format = AudioStreamWAV.FORMAT_16_BITS
	audio.mix_rate = rate
	audio.data = data
	if kind == "crowd":
		audio.loop_begin = 0
		audio.loop_end = count
	return audio

