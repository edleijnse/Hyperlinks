# Hyperlinks

**`chatbot/chatbotclientGuzzle.php` is the main script.** It serves a browser-based PHP chatbot that uses Guzzle to communicate with the OpenAI API. You can ask follow-up questions, attach an image for discussion, or generate an image from a text prompt.

The repository also includes PHP examples for MySQL databases and RESTful web services.

### Run the chatbot locally

You need PHP 8.x with sessions and cURL enabled, Composer, and an OpenAI API key.

1. Save the key as plain text in `api_key` at the repository root, one level above `chatbot`. Keep it out of version control and outside the web root.
2. From the repository root, install Guzzle and start the PHP development server:

   ```sh
   cd chatbot
   composer require guzzlehttp/guzzle
   php -S localhost:8000
   ```

3. Open [the chatbot](http://localhost:8000/chatbotclientGuzzle.php) in your browser.

### Using the chatbot

- **Ask a question:** Enter a prompt and click **ASK**. The page displays the reply below the form. Ask a follow-up to continue the conversation.
- **Ask about an image:** Use **Choose File** to attach a PNG, JPEG, GIF, or WebP image. Check the preview, enter your question, and click **ASK** with image generation off.
- **Generate an image:** Enable the image generation checkbox, describe the image you want, and click **ASK**. This uses the text prompt alone, not the attachment or chat history. The result or an error appears in the conversation instead of a chat reply.
- **Start over:** Click **NEW CHAT** to clear the conversation in the current PHP session.

### How it works

`chatbotclientGuzzle.php` renders the form and handles submissions. `processUserInput()` gets an authenticated Guzzle client from `openai_functions.php` and chooses one of two request paths:

- **Chat:** `get_astra_chat_response()` sends the conversation history and current prompt to OpenAI’s Responses API (`/v1/responses`). The script sets the model to `gpt-6.3-astra`. If you attach a supported image, `handleImageUpload()` encodes it as a Base64 data URL for the current request.
- **Image generation:** `generate_openai_image()` in `openai_functions.php` sends the prompt for image generation without making a second chat request.

The script stores each question and result in `$_SESSION['content_history']`. For uploaded images, the question records `[image attached]` rather than the image itself. Attach the image again if a later question needs it.

### Troubleshooting

- **Upload too large:** Reduce the image size or adjust `upload_max_filesize` and `post_max_size` in `php.ini`. The latter must accommodate the entire form, including the image.
- **API request fails:** Check that PHP can read `api_key` from the parent of its working directory and that your key has access to the requested model.