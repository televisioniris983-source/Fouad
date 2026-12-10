# Fouad
Game
# Fouad's Game - 3D Battle Royale (Python / Ursina)
# Run:  pip install ursina   then   python main.py
# Controls: WASD move, mouse look, Space jump, Left click shoot, 1-4 / Q switch weapon,
#           E pick up item, R restart after the match, M back to menu, Esc quit.
from ursina import *
from ursina.prefabs.first_person_controller import FirstPersonController
import random, math, time as _time

app = Ursina(title="Fouad's Game", borderless=False)
window.color = color.rgb(150, 200, 235)
window.exit_button.visible = False

# ------------------------------------------------------------------ data
CHARS = [
    dict(name='Fouad', key='fouad', hp=100, speed=7.0, top=color.rgb(25, 25, 28), bot=color.rgb(22, 22, 26), skin=color.rgb(224, 173, 133), hat=color.rgb(15, 15, 15)),
    dict(name='Jamal', key='jamal', hp=130, speed=6.0, top=color.rgb(21, 21, 26), bot=color.rgb(42, 42, 48), skin=color.rgb(217, 164, 126), hat=None),
    dict(name='Ryan', key='ryan', hp=85, speed=8.0, top=color.rgb(28, 28, 32), bot=color.rgb(22, 22, 26), skin=color.rgb(230, 185, 150), hat=color.rgb(240, 240, 240)),
    dict(name='9iom', key='9iom', hp=90, speed=7.8, top=color.rgb(20, 20, 22), bot=color.rgb(127, 166, 207), skin=color.rgb(207, 159, 124), hat=None),
    dict(name='Ayoub', key='ayoub', hp=110, speed=7.0, top=color.rgb(74, 42, 32), bot=color.rgb(43, 43, 48), skin=color.rgb(224, 170, 132), hat=None),
    dict(name='Ahmed', key='ahmed', hp=120, speed=6.5, top=color.rgb(19, 27, 48), bot=color.rgb(23, 24, 28), skin=color.rgb(216, 162, 124), hat=None),
]
WEAPONS = [
    dict(name='AR', dmg=14, cd=.14, spread=.012, pellets=1, cost=1, rng=120, auto=True, col=color.dark_gray),
    dict(name='SMG', dmg=9, cd=.08, spread=.03, pellets=1, cost=1, rng=80, auto=True, col=color.gray),
    dict(name='Sniper', dmg=60, cd=1.1, spread=.0, pellets=1, cost=3, rng=250, auto=False, col=color.black),
    dict(name='Shotgun', dmg=9, cd=.8, spread=.07, pellets=6, cost=3, rng=35, auto=False, col=color.brown),
]
LEVELS = [
    dict(name='Level 1', bots=8, acc=.18, dmg=5, speed=3.5),
    dict(name='Level 2', bots=14, acc=.32, dmg=7, speed=4.5),
    dict(name='Level 3', bots=20, acc=.5, dmg=9, speed=5.5),
]
BOT_NAMES = ['Sami', 'Nour', 'Khaled', 'Omar', 'Zaid', 'Layth', 'Hadi', 'Karim', 'Rami', 'Tarek',
             'Jad', 'Bilal', 'Yaser', 'Fadi', 'Majd', 'Wael', 'Anas', 'Iyad', 'Basel', 'Malek']

sel_char, sel_level = 0, 0
state = 'menu'           # menu | play | over
player = None
player_model = None
world_built = False
bots, loot, feed_msgs = [], [], []
hp = max_hp = 100
ammo = 60
inventory = [0]
cur = 0
kills = 0
match_t = 0.0
zone_r = 90.0
last_shot = 0.0
chute = None

# ------------------------------------------------------------------ menu
menu = Entity(parent=camera.ui)
Text("Fouad's Game", parent=menu, origin=(0, 0), position=(0, .42), scale=3, color=color.orange)
preview = Entity(parent=menu, model='quad', texture='fouad_full', scale=(.3, .4), position=(0, .1))
name_txt = Text('', parent=menu, origin=(0, 0), position=(0, -.14), scale=1.6)
Text('Choose character', parent=menu, origin=(0, 0), position=(0, -.19), scale=1.1, color=color.light_gray)
card_buttons = []
level_buttons = []
play_btn = None


def refresh_menu():
    c = CHARS[sel_char]
    preview.texture = f"{c['key']}_full"
    name_txt.text = f"{c['name']}   HP {c['hp']}   Speed {c['speed']}"
    for i, b in enumerate(card_buttons):
        b.color = color.orange if i == sel_char else color.white
    for i, b in enumerate(level_buttons):
        b.color = color.orange if i == sel_level else color.gray


def pick_char(i):
    global sel_char
    sel_char = i
    refresh_menu()


def pick_level(i):
    global sel_level
    sel_level = i
    refresh_menu()


for i, c in enumerate(CHARS):
    b = Button(parent=menu, texture=f"{c['key']}_card", scale=(.12, .17), position=(-.4 + i * .16, -.32))
    b.on_click = Func(pick_char, i)
    card_buttons.append(b)
for i, l in enumerate(LEVELS):
    b = Button(parent=menu, text=l['name'], scale=(.14, .05), position=(-.16 + i * .16, -.45))
    b.on_click = Func(pick_level, i)
    level_buttons.append(b)
play_btn = Button(parent=menu, text='PLAY', color=color.orange, scale=(.25, .07), position=(0, -.14 + .0 + 0.0))
play_btn.position = (.55, -.45)

# ------------------------------------------------------------------ HUD
hud = Entity(parent=camera.ui, enabled=False)
info = Text('', parent=hud, position=(-.85, .47), scale=1.2)
hp_bar = Entity(parent=hud, model='quad', color=color.lime, scale=(.3, .02), position=(-.7, .42), origin=(-.5, 0))
cross = Text('+', parent=hud, origin=(0, 0), scale=2, color=color.red)
msg = Text('', parent=hud, origin=(0, 0), position=(0, .25), scale=2.2, color=color.yellow)
feed = Text('', parent=hud, position=(.45, .47), scale=1, color=color.white)
hint = Text('', parent=hud, origin=(0, 0), position=(0, -.3), scale=1.3, color=color.yellow)
flash = Entity(parent=camera, model='cube', color=color.yellow, scale=.12, position=(.3, -.25, 1.2), enabled=False)

# ------------------------------------------------------------------ world
def make_house(x, z, w, d, h, col):
    t = .6
    parts = []
    def wall(px, pz, sw, sd):
        e = Entity(model='cube', color=col, texture='brick', position=(px, h / 2, pz), scale=(sw, h, sd), collider='box')
        e.texture_scale = (max(1, sw / 3), max(1, h / 3))
        parts.append(e)
    wall(x, z - d / 2, w, t)                       # back
    wall(x - w / 2, z, t, d)                       # left
    wall(x + w / 2, z, t, d)                       # right
    gap = 3.2
    seg = (w - gap) / 2
    wall(x - (gap / 2 + seg / 2), z + d / 2, seg, t)   # front-left
    wall(x + (gap / 2 + seg / 2), z + d / 2, seg, t)   # front-right
    lintel = Entity(model='cube', color=col, position=(x, h - .6, z + d / 2), scale=(gap, 1.2, t), collider='box')
    roof = Entity(model='cube', color=color.rgb(120, 60, 45), position=(x, h + .25, z), scale=(w + 1, .5, d + 1), collider='box')
    floor = Entity(model='cube', color=color.rgb(140, 110, 80), position=(x, .05, z), scale=(w, .1, d))
    return parts + [lintel, roof, floor]


def make_tree(x, z):
    trunk = Entity(model='cube', color=color.brown, position=(x, 1.5, z), scale=(.6, 3, .6), collider='box')
    top = Entity(model='sphere', color=color.rgb(40, 110, 50), position=(x, 4.2, z), scale=(3.2, 3.2, 3.2))
    return [trunk, top]


def build_world():
    global world_built, zone_ring
    ground = Entity(model='plane', texture='grass', texture_scale=(60, 60), scale=(240, 1, 240), collider='mesh', color=color.rgb(130, 170, 110))
    Sky()
    random.seed(7)
    spots = []
    for _ in range(60):
        x, z = random.uniform(-90, 90), random.uniform(-90, 90)
        if abs(x) < 14 and abs(z) < 14:
            continue
        w, d = random.uniform(8, 14), random.uniform(8, 13)
        if any(abs(x - sx) < 20 and abs(z - sz) < 20 for sx, sz in spots):
            continue
        spots.append((x, z))
        make_house(x, z, w, d, random.uniform(4.5, 5.5), random.choice([color.white, color.rgb(230, 200, 170), color.rgb(190, 120, 100), color.rgb(170, 190, 210)]))
    for _ in range(70):
        x, z = random.uniform(-100, 100), random.uniform(-100, 100)
        if any(abs(x - sx) < 11 and abs(z - sz) < 11 for sx, sz in spots):
            continue
        make_tree(x, z)
    random.seed()
    zone_ring = [Entity(model='cube', color=color.rgba(255, 40, 30, 150), scale=(2.5, 14, .4)) for _ in range(72)]
    world_built = True


zone_ring = []


def place_zone():
    for i, e in enumerate(zone_ring):
        a = i / len(zone_ring) * math.tau
        e.position = (math.cos(a) * zone_r, 7, math.sin(a) * zone_r)
        e.rotation_y = -math.degrees(a) + 90
        e.scale_x = max(2.5, math.tau * zone_r / len(zone_ring) + .5)


class Bot(Entity):
    def __init__(self, pos, name, level):
        super().__init__(position=pos)
        col = color.hsv(random.uniform(0, 360), .6, .8)
        self.body = Entity(parent=self, model='cube', color=col, scale=(.7, .9, .4), y=1.15)
        self.legs = Entity(parent=self, model='cube', color=color.rgb(40, 40, 50), scale=(.55, .8, .35), y=.4)
        self.head = Entity(parent=self, model='sphere', color=color.rgb(225, 175, 135), scale=.42, y=1.85)
        self.gun = Entity(parent=self, model='cube', color=color.black, scale=(.1, .12, .8), position=(.35, 1.2, .4))
        self.collider = BoxCollider(self, center=Vec3(0, 1, 0), size=Vec3(.9, 2.0, .9))
        self.bar_bg = Entity(parent=self, model='quad', color=color.black66, scale=(1.3, .14), y=2.5, billboard=True)
        self.bar = Entity(parent=self.bar_bg, model='quad', color=color.lime, scale=(.96, .6), z=-.01, origin=(-.5, 0), x=-.48)
        self.tag = Text(name, parent=self, y=2.9, billboard=True, scale=9, origin=(0, 0), color=color.white)
        self.nm = name
        self.hp = 100
        self.dead = False
        self.cd = random.uniform(.5, 2)
        self.lv = level
        self.turn_t = 0
        self.wander = random.uniform(0, 360)
        self.weapon = random.choice(WEAPONS[:3])

    def hurt(self, dmg):
        self.hp -= dmg
        self.bar.scale_x = max(.001, self.hp / 100 * .96)
        self.bar.color = color.lime if self.hp > 60 else (color.yellow if self.hp > 30 else color.red)
        self.body.blink(color.red, duration=.15)
        if self.hp <= 0 and not self.dead:
            self.dead = True
            self.enabled = False
            return True
        return False


def add_feed(txt):
    feed_msgs.append((txt, _time.time() + 4.5))


def spawn_loot():
    for e in loot:
        destroy(e)
    loot.clear()
    for _ in range(26):
        x, z = random.uniform(-85, 85), random.uniform(-85, 85)
        kind = random.choice(['w', 'w', 'h', 'a', 'a'])
        if kind == 'w':
            wi = random.randint(1, 3)
            e = Entity(model='cube', color=WEAPONS[wi]['col'], scale=(1.2, .25, .3), position=(x, .8, z))
            Text(WEAPONS[wi]['name'], parent=e, billboard=True, y=3, scale=14, origin=(0, 0), color=color.cyan)
            beam = Entity(parent=e, model='cube', color=color.rgba(60, 220, 255, 70), scale=(.3, 18, .3), y=5)
            e.kind, e.wi = 'w', wi
        elif kind == 'h':
            e = Entity(model='cube', color=color.white, scale=.7, position=(x, .8, z))
            Entity(parent=e, model='cube', color=color.red, scale=(1.02, .3, .3))
            Entity(parent=e, model='cube', color=color.red, scale=(.3, 1.02, .3))
            e.kind = 'h'
        else:
            e = Entity(model='diamond', color=color.gold, scale=.6, position=(x, .8, z))
            e.kind = 'a'
        loot.append(e)


def build_player_model():
    global player_model
    if player_model:
        destroy(player_model)
    c = CHARS[sel_char]
    pm = Entity(parent=player)
    Entity(parent=pm, model='cube', color=c['top'], scale=(.7, .9, .4), y=1.15)
    Entity(parent=pm, model='cube', color=c['bot'], scale=(.55, .8, .35), y=.4)
    Entity(parent=pm, model='cube', texture=f"{c['key']}_face", scale=(.45, .45, .45), y=1.85)
    if c['hat']:
        Entity(parent=pm, model='cube', color=c['hat'], scale=(.5, .14, .5), y=2.12)
    Entity(parent=pm, model='cube', color=color.black, scale=(.1, .12, .8), position=(.35, 1.2, .4))
    player_model = pm


def start_match():
    global state, player, hp, max_hp, ammo, inventory, cur, kills, match_t, zone_r, chute
    if not world_built:
        build_world()
    c = CHARS[sel_char]
    lv = LEVELS[sel_level]
    if player is None:
        player = FirstPersonController()
        player.cursor.visible = False
    player.enabled = True
    player.speed = c['speed']
    player.position = (random.uniform(-30, 30), 70, random.uniform(-30, 30))
    player.gravity = .12
    camera.z = -6
    camera.y = 0
    camera.fov = 90
    build_player_model()
    for b in bots:
        destroy(b)
    bots.clear()
    for i in range(lv['bots']):
        while True:
            x, z = random.uniform(-85, 85), random.uniform(-85, 85)
            if abs(x) > 10 or abs(z) > 10:
                break
        bots.append(Bot((x, 0, z), BOT_NAMES[i % len(BOT_NAMES)], lv))
    spawn_loot()
    max_hp = hp = c['hp']
    ammo, inventory, cur, kills, match_t, zone_r = 60, [0], 0, 0, 0.0, 90.0
    if chute:
        destroy(chute)
    chute = Entity(parent=player, model='sphere', color=color.orange, scale=(4, 1.6, 4), y=4.5)
    menu.enabled = False
    hud.enabled = True
    mouse.locked = True
    state = 'play'
    msg.text = ''
    place_zone()
    add_feed('Parachute: steer in the air and land near loot')


def end_match(win):
    global state
    state = 'over'
    mouse.locked = False
    msg.text = ('VICTORY!  ' if win else 'ELIMINATED  ') + f'Kills: {kills}   R = restart   M = menu'
    if player:
        player.enabled = False


def shoot():
    global ammo, last_shot, hp
    w = WEAPONS[inventory[cur]]
    now = _time.time()
    if now - last_shot < w['cd'] or ammo < w['cost'] or player.y > 3 and chute:
        return
    last_shot = now
    ammo -= w['cost']
    flash.enabled = True
    invoke(setattr, flash, 'enabled', False, delay=.05)
    for _ in range(w['pellets']):
        s = w['spread']
        d = (camera.forward + Vec3(random.uniform(-s, s), random.uniform(-s, s), random.uniform(-s, s))).normalized()
        hit = raycast(camera.world_position + camera.forward * 6.2, d, distance=w['rng'], ignore=[player, player_model])
        if hit.hit:
            spark = Entity(model='sphere', color=color.yellow, scale=.18, position=hit.world_point)
            destroy(spark, delay=.15)
            if isinstance(hit.entity, Bot):
                for _k in range(4):
                    p = Entity(model='sphere', color=color.red, scale=.08, position=hit.world_point + Vec3(random.uniform(-.2, .2), random.uniform(-.2, .2), random.uniform(-.2, .2)))
                    destroy(p, delay=.2)
                if hit.entity.hurt(w['dmg']):
                    global kills
                    kills += 1
                    add_feed(f"{CHARS[sel_char]['name']} > {hit.entity.nm} [{w['name']}]")


def pick_up():
    global cur, hp, ammo
    best, bd = None, 3.6
    for e in loot:
        d = distance(e.position, player.position)
        if d < bd and e.kind == 'w':
            best, bd = e, d
    if best:
        if best.wi not in inventory:
            inventory.append(best.wi)
        cur = inventory.index(best.wi) if best.wi in inventory else cur
        add_feed('Picked ' + WEAPONS[best.wi]['name'])
        loot.remove(best)
        destroy(best)


def input(key):
    global cur, state
    if state == 'play':
        if key == 'e':
            pick_up()
        if key == 'q' or key == 'scroll up' or key == 'scroll down':
            cur = (cur + 1) % len(inventory)
        if key in ('1', '2', '3', '4'):
            wi = int(key) - 1
            if wi in inventory:
                cur = inventory.index(wi)
        if key == 'left mouse down':
            shoot()
    elif state == 'over':
        if key == 'r':
            start_match()
        if key == 'm':
            player.enabled = False
            hud.enabled = False
            menu.enabled = True
            state = 'menu'
            refresh_menu()
    if key == 'escape':
        application.quit()


def update():
    global hp, ammo, match_t, zone_r, chute
    if state != 'play':
        return
    dt = time.dt
    match_t += dt
    # parachute
    if chute:
        if player.grounded or player.y < 1.2:
            destroy(chute)
            chute = None
            player.gravity = 1
            hint.text = ''
        else:
            hint.text = 'Descending with parachute - steer with WASD'
    # auto fire
    if held_keys['left mouse'] and WEAPONS[inventory[cur]]['auto']:
        shoot()
    # zone
    zone_r = max(10, 90 - max(0, match_t - 15) * .8)
    place_zone()
    if math.hypot(player.x, player.z) > zone_r:
        hp -= 6 * dt
        hint.text = 'Outside the safe zone!'
    # pickups (auto)
    for e in loot[:]:
        if e.kind in ('h', 'a') and distance(e.position, player.position) < 2:
            if e.kind == 'h':
                hp = min(max_hp, hp + 35)
            else:
                ammo = min(200, ammo + 30)
            loot.remove(e)
            destroy(e)
        elif e.kind == 'w':
            e.rotation_y += 60 * dt
    # bots
    alive = 0
    for b in bots:
        if b.dead:
            continue
        alive += 1
        to = player.position - b.position
        flat = Vec3(to.x, 0, to.z)
        d = flat.length()
        b.cd -= dt
        outside = math.hypot(b.x, b.z) > zone_r
        if outside:
            tgt = math.degrees(math.atan2(-b.x, -b.z))
            b.rotation_y = tgt
            move = True
        elif d < 45 and player.y < 4:
            b.rotation_y = math.degrees(math.atan2(flat.x, flat.z))
            move = d > 14
        else:
            b.turn_t -= dt
            if b.turn_t <= 0:
                b.wander = random.uniform(0, 360)
                b.turn_t = random.uniform(2, 5)
            b.rotation_y = b.wander
            move = True
        if move:
            ahead = raycast(b.position + Vec3(0, .6, 0), b.forward, distance=2.2, ignore=[b])
            if ahead.hit:
                b.wander += random.choice([90, -90, 135])
                b.turn_t = 1.0
                b.rotation_y = b.wander
            else:
                b.position += b.forward * b.lv['speed'] * dt
        if d < 45 and b.cd <= 0 and not outside and player.y < 4:
            b.cd = random.uniform(.5, 1.3)
            los = raycast(b.position + Vec3(0, 1.3, 0), (player.position + Vec3(0, 1, 0) - (b.position + Vec3(0, 1.3, 0))).normalized(), distance=d, ignore=[b])
            if (not los.hit or los.entity == player) and random.random() < b.lv['acc']:
                hp -= b.lv['dmg']
                camera.shake(duration=.15, magnitude=.4)
    # HUD
    w = WEAPONS[inventory[cur]]
    info.text = f"HP {int(max(0, hp))}/{max_hp}   {w['name']}   Ammo {ammo}   Alive {alive + 1}   Kills {kills}   Zone {int(zone_r)}"
    hp_bar.scale_x = .3 * max(0, hp) / max_hp
    hp_bar.color = color.lime if hp > max_hp * .6 else (color.yellow if hp > max_hp * .3 else color.red)
    now = _time.time()
    feed_msgs[:] = [m for m in feed_msgs if m[1] > now]
    feed.text = '\n'.join(m[0] for m in feed_msgs)
    near = [e for e in loot if e.kind == 'w' and distance(e.position, player.position) < 3.6]
    if near and not chute:
        hint.text = f"Press E to pick up {WEAPONS[near[0].wi]['name']}"
    elif not chute and hint.text.startswith('Press E'):
        hint.text = ''
    # end of match
    if hp <= 0:
        end_match(False)
    elif alive == 0:
        end_match(True)


play_btn.on_click = start_match
refresh_menu()
app.run()
