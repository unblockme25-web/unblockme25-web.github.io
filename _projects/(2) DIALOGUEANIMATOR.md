---
name: Dialogue Animator
tools: [Unity]
image: "../../assets/images/dialogueanimator/square.webp"
description: A modularly designed Text plugin for Unity
---

![header](../../assets/images/dialogueanimator/header.webp)

<center><h1>Dialogue Animator</h1></center>
<br>
As a small project, I worked to create a Unity dialogue animator plugin. The idea behind it was to set up the framework for a visual novel style game, or an RPG with text like UNDERTALE or Hollow Knight.

The approach I decided to use was to use Unity's TextMeshPro and use its properties to animate individual parts of text. The tool created allows users to add effects such as: typewriter, fade in and letter shake. The tool also allows for voice lines and can be connected to NPC animations.
The system also allows for Unity Event calls on specific actions such as: Button Presses and End of Dialogue Chains. This can be used to trigger anything, I personally have used it to unlock achievements, start quests or play animations. 
The entire system was designed around the core pillar of being modular, it's easily editable with a few of my peers using the tool to create their own dialogue chains.

This project had a bit of scope creep and ended up pushing my understanding of Unity's TextMeshPro, plugin system, Unity Events and character animations. I have used this plugin in Blast Protocols NPC systems, check out the game if you'd like to see an example of the output in action :)

<p class="text-center">
</p>

{% capture carousel_images %}
../../assets/images/dialogueanimator/1.webp
../../assets/images/dialogueanimator/2.webp
{% endcapture %}
{% include elements/carousel.html %}
