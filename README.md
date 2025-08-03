name: Build PixelFest Demo

on:
  push:
    branches: [ main ]

jobs:
  build_html:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v2
    - name: Install Godot
      uses: firebelley/setup-godot@v2
      with:
        godot-version: "4.0"
    - name: Export HTML5
      run: godot --export "HTML5" "pixelfest_html.zip"
    - name: Upload Release
      uses: softprops/action-gh-release@v1
      with:
        tag_name: demos-v1
    - name: Upload Asset
      uses: softprops/action-gh-release@v1
      with:
        files: pixelfest_html.zip
[gd_project]
config_version=4
[gd_scene load_steps=2 format=3 uid="UID_MAIN"]
[node name="Main" type="Node2D"]
script = ExtResource( 1 )
[node name="Player" type="KinematicBody2D" parent="."]
position = Vector2(100, 300)
extends KinematicBody2D

var speed = 200
var velocity = Vector2.ZERO

func _physics_process(delta):
    velocity.x = Input.get_action_strength("ui_right") - Input.get_action_strength("ui_left")
    velocity.x *= speed
    move_and_slide(velocity)
    # PixelFest Godot Project

Proyecto base para Pixel Fest, juego 2D estilo plataforma en Godot Engine 4.
git init
git add .
git commit -m "Primer commit Pixel Fest base"
git branch -M main
git remote add origin https://github.com/josdvg-droide
/PixelFest-Godot.git
git push -u origin main
