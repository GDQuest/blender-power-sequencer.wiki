# Docs

Notes
-----

All tools with the smart label adapt to your selection. They're the
add-on's core features.

Ripple edit, push underlying audio strips When you extend a strip with
Ripple Edit, if Blender has to push a strip to its right, all strips
under the sequence you grabbed will offset by the same amount. If
there's nothing after the strip the underlying strips won't move.

Learn to edit faster with Blender
---------------------------------

This documentation isn't only about PS. It's a collection of mini
tutorials, an ever-growing list of all the tricks I can find to work
more efficiently.

General philosophy
------------------

The goal is to give you the least amount of setup and customization work
possible. You won't find loads of options for every tool. Instead they
try to react to the current selection and situation.

PS stays true to Blender's design when possible:

-   Non modal editing. You press a key, the change happens instantly

It also avoids filling the cluncky VSE properties panel. It provides a
lean contextual menu. To change some important defaults for your videos
you'll find sliders in the preferences. To change the settings of one
tool on the fly, while working, press F6. This works with any Blender
operator.

As content creators, whether you produce vlogs, podcasts, edit live
streams, conferences or screencasts, you need to make lots of cuts.
That's what PS focuses on at the moment. It helps you edit videos
faster.

Edit with the mouse
-------------------

### Cut gaps

<kbd>Ctrl</kbd> <kbd>Click</kbd> on a gap

"Cut" gaps with the mouse like you cut strips. Click on a gap between
two blocks to remove it. It's faster than moving the time cursor and
pressing &lt;kbd&gt;backspace&lt;/kbd&gt;.

Tricks to trim parts of a sequence

Cut with mouse trim This tool detects if you're on the right or the left
side of the strip. If you trim around the middle it sometimes shortens
the wrong side.

### Trim to surrounding cuts

<kbd>Shift</kbd> <kbd>Alt</kbd> <kbd>Action Click</kbd>

Find the two closest cuts, trims and deletes all strips above in the
range but leaves some margin. Removes the newly formed gap. This is the
fastest way to remove some extra footage or audio when you edit audio
and video out of sync. The tool cuts strips, moves handles, leaves some
extra footage and removes gaps for you with a single click.

#### Cut, snap, and remove the gap

In some configurations this trick works well

Insert a cut from where you want to trim Press shift G to grab the
strip's handle on the fly. You need to place your cursor close to
the handle Hold the Ctrl key down and move the cursor to snap to
another cut Ctrl Click on the new gap to remove it

Grab a cut
------------

By default Blender lets you Shift Alt Select on a handle next to a cut
to select the two handles on either side of the cut. Then you press G to
grab it.

In Power Sequencer, place your mouse cursor near a cut and press Shift G
to both select and grab it on the fly.

Concatenate strips smart
------------------------

&lt;kbd&gt;C&lt;/kbd&gt; (Replaces the 'Change Input' menu)

Concatenate snaps strips together as a continuous block. It removes gaps
in a given channel in the timeline. If you select a single strip, it
finds the next one in the channel and concatenates it for you. It also
selects the concatenated strip so you can chain it as many times as you
want.

If you select multiple strips, it only concatenates your selection.

&lt;kbd&gt;Shift&lt;/kbd&gt; &lt;kbd&gt;C&lt;/kbd&gt;

If you select a single strip it concatenates all the next strips in the
channel. Useful if you edit audio and video from different sources and
want to remove gaps per channel.

### Technique

To reduce the length of some audio, in a screencast, cut your audio
strips with Mouse Cut and Mouse Trim. If you want to cut the audio
independently from the video, you'll be left with short strips with gaps
between them. You can use concatenate to remove the gaps between them.

Press B to border select the audio strips Press Shift C to concatenate
the selection

If there's only two or three strips, select only the first one, and
press Shift C as many times as you need. Power Sequencer will find the
next strips in the channel for you.

Understanding snapping in the VSE
---------------------------------

Blender relies a lot on keyboard shortcuts. In the VSE, your best ally
is probably snapping. Keep the Ctrl key down to snap to sequence cuts.
You can snap anything you grabbed:

-   Entire strips
-   Groups of strips
-   Strip handles
-   The time cursor itself

How strips behave when you move or resize them and they overlap
---------------------------------------------------------------

When you grab a strip and it overlaps another it turns red. Release the
mouse button and the strip will snap to the closest strip. If it
overlaps the left half of the strip it repositions on the left. If it
overlaps the right half it jumps to the right. If there's not enough
space for it it'll move to the end of the channel. You can grab strips
with Right Click and by moving the mouse cursor. This means you can
often loosely move strips to snap them to others in the sequencer.

tips: to reduce the gap between two strips that are far from one
another.

-   Grab the first strip with Right Click
-   Loosely place it on top of the other and release it on the other. It
    repositions and snaps to the second strip
-   Press G and keep the Shift key down to grab and nudge the first
    strip's position. This gives you great control over the gap.

Toggle preview the selection
----------------------------

Ctrl Alt P

This tool sets the start and end frame of the preview range to fit the
selection. Press again to set the timeline back to fit the full edit.

The fastest audio editor
------------------------

The VSE isn't the most flexible tool when it comes to audio. You can't
process it with fancy effects or use an audio mixer. But you

Performances
------------

Unlike the rest of Blender, the VSE uses only one single CPU core for
video preview and rendering. You won't be able to work with your video
at full resolution, even with a fast computer. This is one of the tool's
biggest limitations at the moment.

### Audio and waveforms

Blender recalculates the strips' previews every time you undo a change.
This affects the audio waveforms. The longer the source material, the
longer it takes to recalculate it. That's why you want to work with
short material: up to 10 minutes per video or audio file works best. If
you work with long recordings, like a livestream or a conference you'll
want to chop up the footage before you edit it. You can do this with
ffmpeg:

``` ffmpeg -i source.mp4 -ss 0 -t 593.3 -c copy part1.mp4 ```

### The source file formats you should use

### Always use videos that have the same framerate

### Generate proxies faster with ffmpeg and python

### Rendering

Yes, it's slow. But it's not as bad as it seems. As we discussed before
Blender only uses one CPU core to preview, render, and encode
sequencer-based projects. This means while it's rendering you're free to
keep working. Unlike most programs Blender smartly manages resources so
you can still use your computer during renders. While a video renders in
the background you can edit the next one, prepare the video's release,
write a new script, graphic design work... you may even render three
videos at a time and still be able to use your computer!

&lt;span class="note"&gt;If you do motion design it will still use all
the available resources to render scene strips.&lt;/span&gt;

Snapping
--------

# Import and export

Import local footage
--------------------

### Scale all images to their original proportions

Drag the time cursor over the strips so Blender initializes them. I
haven't found a workaround yet. Press T to add a transform strip and
scale all image strips to their initial proportions.

# Fades and crossfades

Fades
-----

Press F to fade all selected strips in and out. Alt F replaces all fades
with a fade out and Ctrl F replaces all fades with a fade in.

The fade uses the strip's current opacity as a maximum value. If you
don't change the strips' opacity it'll go from full transparent to
opaque.

## Crossfades


Cross vs Gamma Cross

# Workflow tips

Reuse your files and designs
----------------------------

Use a shared folder

Generate proxies faster with ffmpeg and the utils/ script
---------------------------------------------------------
