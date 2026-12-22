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
   Remark Ed Leijnse: I have to start with localhost:8765 in stead of 8000. This starts a local web server on port 8000. You can access the chatbot by opening [http://localhost:8000/chatbotclientGuzzle.php](http://localhost:8000/chatbotclientGuzzle.php) in your browser.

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

### Debugging with Xdebug and PhpStorm

Breakpoint debugging of `chatbotclientGuzzle.php` requires Xdebug 3 for your PHP version. PHP 8.6 has no stable release yet, so build it from the Xdebug master branch (`phpize && ./configure && make && make install`); for PHP 8.5 and older, `pecl install xdebug` is enough.

1. Enable the extension, for example in `/opt/homebrew/etc/php/8.6/conf.d/99-xdebug.ini`:

   ```ini
   zend_extension=xdebug.so
   xdebug.mode=debug
   xdebug.start_with_request=yes
   xdebug.client_host=127.0.0.1
   xdebug.client_port=9003
   xdebug.idekey=PHPSTORM
   xdebug.log_level=0
   ```

   Verify with `php -v`, which must report “with Xdebug”.

2. Start the development server **from the `chatbot` directory**, otherwise `api_key` is looked up outside the repository:

   ```sh
   cd chatbot
   php -S localhost:8765 -t .
   ```

   Restart the server after changing the Xdebug configuration; a process started earlier keeps the old settings.

3. In PhpStorm, the project already ships a server `localhost:8765` (`.idea/php.xml`) and the run configuration `chatbotclientLocal` (`.idea/runConfigurations/chatbotclientLocal.xml`), which opens `http://localhost:8765/chatbotclientGuzzle.php`. Check that `Settings → PHP → Debug` uses port 9003.
4. Enable **Run → Start Listening for PHP Debug Connections** (the phone handset icon), set breakpoints, and reload the page or click **ASK**. Accept the “Incoming connection from Xdebug” dialog when it appears.

Useful breakpoints are `initSession()` and `processUserInput()` for request handling, the `/v1/responses` call in `get_astra_chat_response()` for the API request, and `handleImageUpload()` for the upload path.

Without Xdebug you can still inspect `error_log()` output in the console of the `php -S` process, and show errors in the browser by starting the server with `-d display_errors=1 -d error_reporting=E_ALL`.

### Troubleshooting

- **Upload too large:** Reduce the image size or adjust `upload_max_filesize` and `post_max_size` in `php.ini`. The latter must accommodate the entire form, including the image.
- **API request fails:** Check that PHP can read `api_key` from the parent of its working directory and that your key has access to the requested model. A 401 usually means the server was started from the wrong directory.
- **Debugger never stops:** Make sure PhpStorm is listening, port 9003 is free (`lsof -i :9003`), and the server was started after Xdebug was enabled. If too many sessions are triggered, set `xdebug.start_with_request=trigger` and append `?XDEBUG_SESSION=PHPSTORM` to the URL.