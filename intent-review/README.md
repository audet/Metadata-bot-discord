# Metadata Bot: how it uses the Message Content intent

## Step 1: The bot detects metadata

A member posts an AI-generated PNG. The bot receives the message, reads the attachment in memory and finds generation metadata inside the file. It then adds the 🔍 reaction (count: 1), so members know there is metadata to read.

This step needs the Message Content intent: without it, Discord doesn't send the attachment to the bot. Images without metadata get no reaction.

![The bot has added a magnifying glass reaction to a posted image](./step-1-bot-detects-metadata.png)

## Step 2: A member asks for the metadata

The member clicks 🔍 (count: 2). The bot fetches that message and reads its attachment again, which also needs the Message Content intent.

![The reaction count is now 2](./step-2-member-clicks.png)

## Step 3: The bot sends the metadata by DM

Only the member who clicked receives it. The DM contains the prompt ("a shiny marble with earth inside it"), the generation settings, a copy of the image and a link to the original message. The image and metadata are processed in memory and are not saved.

![The DM with the metadata, the image and a link to the original message](./step-3-metadata-dm.png)
