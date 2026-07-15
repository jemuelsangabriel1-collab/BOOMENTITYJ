import os
import json
import zipfile

# 1. Define Folder Structure
base_dir = "Boomtity_Addon"
bp_dir = os.path.join(base_dir, "Boomtity_BP")
rp_dir = os.path.join(base_dir, "Boomtity_RP")

print("Creating folder directories...")
os.makedirs(os.path.join(bp_dir, "entities"), exist_ok=True)
os.makedirs(os.path.join(rp_dir, "entity"), exist_ok=True)
os.makedirs(os.path.join(rp_dir, "render_controllers"), exist_ok=True)
os.makedirs(os.path.join(rp_dir, "textures", "entity", "boomtity"), exist_ok=True)

# 2. Define File Contents
bp_manifest = {
  "format_version": 2,
  "header": {
    "description": "Boomtity Behavior Pack",
    "name": "Boomtity BP",
    "uuid": "4c8f5e71-9b16-432d-98ab-31f0a20268aa",
    "version": [1, 0, 0],
    "min_engine_version": [1, 20, 0]
  },
  "modules": [
    {
      "description": "Boomtity Behavior Pack",
      "type": "data",
      "uuid": "9c8f5e71-9b16-432d-98ab-31f0a20268ab",
      "version": [1, 0, 0]
    }
  ],
  "dependencies": [
    {
      "uuid": "2c8f5e71-9b16-432d-98ab-31f0a20268ac",
      "version": [1, 0, 0]
    }
  ]
}

rp_manifest = {
  "format_version": 2,
  "header": {
    "description": "Boomtity Resource Pack",
    "name": "Boomtity RP",
    "uuid": "2c8f5e71-9b16-432d-98ab-31f0a20268ac",
    "version": [1, 0, 0],
    "min_engine_version": [1, 20, 0]
  },
  "modules": [
    {
      "description": "Boomtity Resource Pack",
      "type": "resources",
      "uuid": "7c8f5e71-9b16-432d-98ab-31f0a20268ad",
      "version": [1, 0, 0]
    }
  ]
}

boomtity_bp = {
  "format_version": "1.20.0",
  "minecraft:entity": {
    "description": {
      "identifier": "custom:boomtity",
      "is_spawnable": True,
      "is_summonable": True,
      "is_experimental": False
    },
    "component_groups": {
      "boomtity:normal": {
        "minecraft:variant": { "value": 0 },
        "minecraft:movement": { "value": 0.25 },
        "minecraft:navigation.walk": { "can_path_over_water": True },
        "minecraft:behavior.look_at_player": { "priority": 1, "look_distance": 16.0 },
        "minecraft:behavior.random_stroll": { "priority": 2, "speed_multiplier": 0.8 },
        "minecraft:on_hurt": {
          "event": "boomtity:become_mad",
          "target": "self"
        },
        "minecraft:entity_sensor": {
          "sensor_range": 10.0,
          "require_all_players": True,
          "event_filters": {
            "all_of": [
              { "test": "is_family", "subject": "other", "value": "player" },
              { "test": "has_target", "subject": "other", "operator": "!=", "value": True }
            ]
          },
          "event": "boomtity:become_creepy"
        }
      },
      "boomtity:mad": {
        "minecraft:variant": { "value": 1 },
        "minecraft:movement": { "value": 0.45 },
        "minecraft:behavior.nearest_attackable_target": {
          "priority": 1,
          "entity_types": [
            {
              "filters": { "test": "is_family", "subject": "other", "value": "player" },
              "max_dist": 20
            }
          ]
        },
        "minecraft:behavior.melee_attack": { "priority": 2, "speed_multiplier": 1.4 },
        "minecraft:exploding": {
          "fuse_length": 1.5,
          "fuse_lit_by_charger": True,
          "power": 3,
          "causes_fire": False,
          "destroy_blocks": True
        }
      },
      "boomtity:creepy": {
        "minecraft:variant": { "value": 2 },
        "minecraft:movement": { "value": 0.15 },
        "minecraft:behavior.stalk_and_stare": {
          "priority": 1,
          "speed_multiplier": 1.0,
          "stare_distance": 8.0,
          "stalk_distance": 15.0
        },
        "minecraft:entity_sensor": {
          "sensor_range": 6.0,
          "event_filters": {
            "all_of": [
              { "test": "is_family", "subject": "other", "value": "player" }
            ]
          },
          "event": "boomtity:become_mad"
        }
      }
    },
    "components": {
      "minecraft:type_family": { "family": [ "monster", "boomtity" ] },
      "minecraft:health": { "value": 40, "max": 40 },
      "minecraft:collision_box": { "width": 0.6, "height": 1.9 },
      "minecraft:physics": {}
    },
    "events": {
      "minecraft:entity_spawned": {
        "add": { "component_groups": [ "boomtity:normal" ] }
      },
      "boomtity:become_mad": {
        "remove": { "component_groups": [ "boomtity:normal", "boomtity:creepy" ] },
        "add": { "component_groups": [ "boomtity:mad" ] }
      },
      "boomtity:become_creepy": {
        "remove": { "component_groups": [ "boomtity:normal", "boomtity:mad" ] },
        "add": { "component_groups": [ "boomtity:creepy" ] }
      },
      "boomtity:become_normal": {
        "remove": { "component_groups": [ "boomtity:mad", "boomtity:creepy" ] },
        "add": { "component_groups": [ "boomtity:normal" ] }
      }
    }
  }
}

boomtity_rp_entity = {
  "format_version": "1.10.0",
  "minecraft:client_entity": {
    "description": {
      "identifier": "custom:boomtity",
      "materials": { "default": "entity_alphatest" },
      "textures": {
        "normal": "textures/entity/boomtity/normal",
        "mad": "textures/entity/boomtity/mad",
        "creepy": "textures/entity/boomtity/creepy"
      },
      "geometry": { "default": "geometry.humanoid" },
      "animations": {
        "move": "animation.humanoid.move",
        "look_at_target": "animation.humanoid.look_at_target",
        "swelling": "animation.creeper.swelling"
      },
      "animation_controllers": [
        { "move": "controller.animation.humanoid.move" }
      ],
      "render_controllers": [ "controller.render.boomtity" ],
      "spawn_egg": { "base_color": "#000000", "overlay_color": "#ff0000" }
    }
  }
}

boomtity_render = {
  "format_version": "1.10.0",
  "connector:render_controllers": {
    "controller.render.boomtity": {
      "arrays": {
        "textures": {
          "Array.skins": [
            "Texture.normal",
            "Texture.mad",
            "Texture.creepy"
          ]
        }
      },
      "geometry": "Geometry.default",
      "materials": [ { "*": "Material.default" } ],
      "textures": [ "Array.skins[query.variant]" ]
    }
  }
}

# 3. Write Files to System
print("Writing JSON configurations...")
with open(os.path.join(bp_dir, "manifest.json"), "w") as f:
    json.dump(bp_manifest, f, indent=2)

with open(os.path.join(bp_dir, "entities", "boomtity.json"), "w") as f:
    json.dump(boomtity_bp, f, indent=2)

with open(os.path.join(rp_dir, "manifest.json"), "w") as f:
    json.dump(rp_manifest, f, indent=2)

with open(os.path.join(rp_dir, "entity", "boomtity.entity.json"), "w") as f:
    json.dump(boomtity_rp_entity, f, indent=2)

with open(os.path.join(rp_dir, "render_controllers", "boomtity.render_controllers.json"), "w") as f:
    json.dump(boomtity_render, f, indent=2)

# 1x1 Minimal Black PNG binary data (so the game doesn't crash on empty skins)
dummy_png = b'\x89PNG\r\n\x1a\n\x00\x00\x00\rIHDR\x00\x00\x00\x01\x00\x00\x00\x01\x08\x02\x00\x00\x00\x90wS\xde\x00\x00\x00\x0cIDATx\x9cc`\x60\x60\x60\x00\x00\x00\x04\x00\x01\xf6\x175\x14\x00\x00\x00\x00IEND\xaeB`\x82'
for skin in ["normal", "mad", "creepy"]:
    with open(os.path.join(rp_dir, "textures", "entity", "boomtity", f"{skin}.png"), "wb") as f:
        f.write(dummy_png)

# 4. Compile into a single .mcaddon file
print("Packaging into Boomtity.mcaddon...")
output_filename = "Boomtity.mcaddon"
with zipfile.ZipFile(output_filename, 'w', zipfile.ZIP_DEFLATED) as zipf:
    for root, dirs, files in os.walk(base_dir):
        for file in files:
            file_path = os.path.join(root, file)
            arcname = os.path.relpath(file_path, base_dir)
            zipf.write(file_path, arcname)

print(f"\nSUCCESS! '{output_filename}' has been created in your directory.")
