---
title: "How Claude and I 3D print these days"
date: 2026-12-12T10:26:09+01:00
tags: ["ai", "3Dprinting", "homelab", "family"]
categories: ["crafting"]
draft: false
---

I've been 3D printing on my Voron 2.4 for a while now, and with the
constant upgrades over the years it's turned into a solid machine. However, I've
always been a bit frustrated by the manual work of putting the STL model into
the slicer software that creates the movements for the 3D printer. Basically a
step-by-step instruction set for how to print my model, including supports,
color changes, speed, temperature, etc.

So Claude and I decided to automate it by creating a small tool that holds my
OrcaSlicer config and can even start the print if I press the button. It talks
to the printer, which runs Klipper, through the Moonraker API, while OrcaSlicer
itself runs headlessly in my k8s cluster.

I can now upload and list all my STL files, and if I open one I can view the
details of that particular print and see what it will look like after 5 layers,
for instance, or do most of the other things I used to do in my slicer.

<img src="/print_inspector.png" alt="Inspecting a print before sending it off" width="100%"/>

Now that my models were so easy to slice and send to the printer, it felt like
an enormous amount of work to use FreeCAD to design them. A skill I have spent a
couple of years now learning. My problem here is that I often have an idea of
what I want, but actually creating the model takes a lot of trial and error.
Luckily I found [solidcraft](https://solidcraft.io), an open source parametric CAD
tool, very much like FreeCAD, but unlike FreeCAD it has amazing MCP capabilities,
and now I can have Claude design my models. And boy does it design stuff!

<img src="/cad_models.png" alt="Models designed by Claude" width="100%"/>

Here I now get a list of the CAD projects that I have made using this workflow,
and we can take a small sneak peek at what will be my son's xmas present: a
'krabbeklo' printed shell on top of the Freenove tank kit (with grabbers to pick
up stuff). I gave Claude all the reference documentation for the tank and it
recreated the existing structures to scale, so we could create a shell on top
that fits perfectly. Now I just have to complete the build before xmas.

<img src="/krabbeklo.png" alt="Krabbeklo, the tank shell" width="100%"/>

I haven't talked about my 'family-agent' project yet (I'll write more about it
in a later post), but I
found a really great use for it here since my wife also loves the 3D printer,
but doesn't have the in-depth knowledge of how it works to launch prints on her
own. I typically end up having her send me an email, then I
download the model, get it sliced, make sure it will print well, and
then finally print it... But hold on, didn't we just solve most of that? The remaining
part is the family-agent, which is basically an LLM that connects to a Matrix chat server
that we all use. So this is how my wife prints now: she posts a message with
the STL file of the model she wants printed.

<img src="/bad_print_chat.png" alt="The first print proposal" width="100%"/>

This would have worked, but the rough edges the supports would have left
wouldn't work for this print. So I asked it to flip it. Even though it warned that
this position might be unstable, I knew my printer could handle it just
fine, and it did!

<img src="/good_print_chat.png" alt="The second print proposal" width="100%"/>

Even if it used tree supports and not regular supports, I was happy enough with it
that I gave it the ✅ and the print kicked off.
Now the printer is getting a whole lot more use, and I don't have to fiddle
with loading it up. #winning :D

And the family-agent is becoming the gateway for my family to finally use more
of the stuff I have running in the homelab.
