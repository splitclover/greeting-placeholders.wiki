# Creating placeholders
To add custom placeholders to a card, look for the "Edit Placeholders" button that's located next to "Alt. Greetings" above the First message text box.
## Add placeholder entry
The newly opened menu reveals the placeholders attached to the current character. To add a new entry, press the "Add Placeholder" button.

Each entry has five fields:
1. Plaintext name
2. Variable name
3. Default value
4. Preset values
5. Example usage

Strictly speaking, only the variable name is required, as duplicate variables (empty ones too) get removed. The other values are meant to improve the user experience when creating new chats:

![Input screen](https://github.com/user-attachments/assets/513b4ed2-72aa-4212-9e52-8c58b32152cb)

1. The plaintext name is the user-facing name.
2. The variable name will be used for macros {{pl::varname}}, avoid special characters.
3. Default values are used if the user hasn't finished entering all values.
4. Preset values add a dropdown for the user to choose predefined values.
5. Example usage is meant to show how the placeholder is going to be used, this could help for grammar. You can use the corresponding placeholder {{pl::varname}} here, it will be highlighted and updated on user input.

Once finished, press Save as Cancel discards all changes. These placeholders are saved to the card itself, so exporting/importing include the set placeholders.
