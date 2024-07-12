# Greeting placeholders extension

Placeholders allow you to customize and personalize your character's greeting dynamically. They're useful for elements that might change between chats, such as the user's nickname, specific details about the conversation setting, or any variable information you want to include in your roleplay.

## What are Placeholders?

Placeholders are one-time variables that you can define for each character card. When you start a new chat with a character that has placeholders, you'll be prompted to fill in values for each placeholder. These values will be filled in the greeting message (including swipes).

## How to Use Placeholders

1. **In Character Creation**: You can add placeholders to a character card by clicking the "Edit Placeholders" button next to "Alt. Greetings" above the First Message text box. For detailed instructions on creating placeholders, click the help icon in the placeholder editing menu.

2. **In Chats**: Use placeholders in the character's greeting by writing `{{pl::varname}}`, where `varname` is the variable name you defined for the placeholder.

   Example: If you have a placeholder for the user's nickname with the variable name "nickname", you could use it like this:

   "Hello, {{pl::nickname}}! How are you today?"

3. **Starting a New Chat**: When you start a new chat with a character that has placeholders, you'll be prompted to fill in the values for each placeholder before the conversation begins.

## Best Practices

- Keep variable names simple and descriptive, duplicate variable names get discarded when saving
- Consider using preset values for commonly used options
- Use the example usage field to demonstrate how the placeholder will appear in context, the corresponding macro can be used here to highlight the placeholder

![Input screen](https://github.com/user-attachments/assets/513b4ed2-72aa-4212-9e52-8c58b32152cb)

## Limitations

- Placeholders are specific to each character card and don't carry over between different characters
- The values for placeholders are set at the start of a new chat and can't be changed mid-conversation without starting a new chat
- This only affects the greeting when creating a new chat. Placeholders in the character's definition do NOT get replaced (yet? Might add later if demand is high enough)

For more detailed information on creating and managing placeholders, click the help icon in the placeholder editing menu. [Wiki: Creating placeholders](https://github.com/splitclover/greeting-placeholders/wiki/Creating-placeholders)
