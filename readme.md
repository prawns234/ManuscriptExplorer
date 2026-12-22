# Manuscript Explorer

Manuscript Explorer is a free Windows application for exploring historic
documents by linking passages on an image to transcriptions, translations
and research notes.

A translation presented separately from a manuscript can be difficult to
follow. Manuscript Explorer keeps each interpretation connected to the
precise area it describes, helping readers examine the handwriting,
compare readings and gradually become familiar with the text.

## Features

- Draw polygons around passages, individual words or other features.
- Record a transcription, English translation and comments for each entry.
- Select an entry to display its polygon and scroll to its location.
- Copy the area inside a polygon for examination in another application,
  including ChatGPT.
- Create overlapping annotations, such as a surname within a longer passage.
- Sort entries by their position on the document.
- Adjust the display using splitters to give more space to the image or text.
- Save annotations in a separate JSON markup file.

The original image is never changed. The markup stores text and polygon
coordinates in pixels; it does not contain a copy of the image.

## Requirements

- A 64-bit Windows PC for the supplied Windows executable.
- A document image.

No OpenAI API key is required. Transcriptions and translations can be entered
manually or copied from another application. Using ChatGPT is optional.

## Download and run

Download the application ZIP from this repository's **Releases** section.

Extract the ZIP into a folder, then run `ManuscriptExplorer.exe`.
No installer is required.

The source-code download is intended for developers. To run the application,
choose the release download containing the executable.

A console application is provided to download a sample image. Run this first if
requires

## Getting started

1. Load a document image.
2. Choose **New Item**.
3. Click around the passage to draw a polygon.
4. Complete the polygon using the middle mouse button and confirm it.
5. Press **Apply** to commit the entry.
6. Enter its transcription, English translation and any comments.
7. Press **Apply** again to commit the text.
8. Choose **Save Markup** to save your work.

Use **Cancel** or **Escape** to cancel the current activity.

**Apply** commits an edit within the application.
**Save Markup** writes the document's annotations to disk.

## Working with ChatGPT

One possible workflow is:

1. Create and apply a polygon around a passage.
2. Use **Copy Crop** to copy the selected area.
3. Paste it into ChatGPT and request a transcription or translation.
4. Discuss uncertain letters or words as needed.
5. Copy the resulting text into Manuscript Explorer.
6. Apply the changes and save the markup.

Manuscript Explorer does not submit images to an AI service itself.

AI readings can contain mistakes. Treat them as suggestions to investigate,
and use the comments field to record uncertainty and alternative readings.

## Viewing existing work

Load the original image and its corresponding markup JSON file.

Select an entry in the list to display its text and polygon. The image
scrolls to the selected passage.

Move the horizontal and vertical splitters to adjust the space available
for the manuscript, entry list and text panels.

## Saving and sharing

**Save Markup** saves to the current markup filename. If no filename has
been chosen, it asks for one.

**Save As** lets you save a separate copy under another name.

To share annotated work, supply both the image and its markup JSON file.
Keep the image at its original dimensions: resizing or cropping it changes
the relationship between the image and the polygon coordinates.

Only share images and other material you have permission to redistribute.

## Demonstration

The supplied demonstration uses historic court-roll text rendered in a
modern calligraphic typeface. It is a typeset example, not a photograph
or facsimile of an original manuscript.

It demonstrates how passages can be linked to transcriptions, translations
and comments.

## Building from source

The application is written in Delphi using the Visual Component Library
(VCL), and developed with Delphi 13 Community Edition.

Open `ManuscriptExplorer.dproj` in Delphi and build the project.
For a standalone executable, disable **Link with runtime packages**.

## Project status

This is an initial public release. It has been developed and tested through
practical work with historic court rolls.

Bug reports and suggestions are welcome through GitHub Issues. Please
include the steps needed to reproduce a problem and a screenshot where useful.

## Author

Frank Corr