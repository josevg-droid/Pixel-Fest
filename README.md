# Pixel-Fest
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
git remote add origin https://github.com/TU_USUARIO/PixelFest-Godot.git
git push -u origin main
