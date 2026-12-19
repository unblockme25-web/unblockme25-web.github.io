---
name: Dialogue Animator
tools: [Unity]
image: "../../assets/images/cart/square.webp"
description: A modularly designed Text plugin for Unity
---

![header](../../assets/images/cart/header.webp)

<center><h1>Dialogue Animator</h1></center>
<br>
As a small project, I worked to create a Unity dialogue animator plugin. The idea behind it was to set up the framework for a visual novel style game, or an RPG with text like UNDERTALE or Hollow Knight.

The approach I decided to use was to use Unity's TextMeshPro and use its properties to animate individual parts of text. The tool created allows users to choose to add appearing effects such as: typewriter, fade in. Or it can have a static effect like Shaking. The text also allows for randomised dialogue voices per character or per line.
The system also allows for Unity Event calls on specific actions such as: Button Presses and End of Dialogue Chains. This means others can use it to unlock achievements, start quests or play animations when needed. 
The entire system was designed to be modular in mind, and is easily editable with a few of my peers using the tool to create their own dialogue chains.

This project pushed my understanding of Unity's TextMeshPro, plugin system and Unity Events. I have used this plugin in Blast Protocols NPC systems, check out the game  if you'd like to see an example of the output in action :)


<p class="text-center">
{% include elements/button.html link="https://party-animals-e.itch.io/blast-protocol" text="Play it on Itch!" %}
</p>

{% capture carousel_images %}
../../assets/images/cart/1.webp
../../assets/images/cart/2.webp
../../assets/images/cart/3.webp
{% endcapture %}
{% include elements/carousel.html %}
