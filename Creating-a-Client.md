<div align="center">
<h1><code>🤖➕</code><br><br>Creating a Bot</h1>
</div>

This page will explain the basics of building a bot with Voltare.

### `🤖📄` Defining a Config
To start, you will need a configuration object. VOltare clients use a constructing object argument as it's config.  
You can use modules like [`config`](https://npm.im/config) for this, but in this example, a JSON file will be used.

<details>
  <summary><img src="https://api.iconify.design/logos:javascript.svg" height="13"> JavaScript</summary>

```js
const { VoltareClient } = require('voltare');
const config = require('./config.json');

const client = new VoltareClient(config);
```
</details>
<details>
  <summary><img src="https://api.iconify.design/logos:typescript-icon.svg" height="13"> TypeScript</summary><br>

> This requires having `resolveJsonModule` enabled in the `tsconfig.json` compiler options.
```ts
import { VoltareClient } from 'voltare';
import config from './config.json';

export const client = new VoltareClient(config);
```
</details>

#### Example Config
```js
{
  login: {
    type: 'bot',
    token: 'XXX'
  },
  prefix: '!',
  mentionPrefix: true,
  elevated: '01FE...'
}
```

##### `login`
The `type` can be either `bot`, `user` or `session`.  
- When using the `bot` type, you must specify a `token` in the login options.  
- when using the `user` type, you must specify an `email` and a `password`.  
- When using the `session` type, you must specify a `user_id` and a `session_token`.

##### `prefix`
A string or an array of strings that can be recognized as a prefix to a command. Optional.

##### `mentionPrefix`
Whether or not to use the bot's mention as a prefix, defaults to false.

##### `elevated`
A string or an array of strings of user IDs that will have elevated access and have the `voltare.elevated` permission.

### `🤖⚙️` Managing the bot
If you want the revolt.js Client, you can get that from `client.bot`.

To connect the bot to Revolt, use `client.connect`.
```js
// Connects the bot to Revolt. Use this instead of `client.bot.loginBot/login/existingSession` so that modules can recognize the event.
await client.connect();

// Disconnects the bot to Revolt. Use this instead of `client.bot.reset/logout` so that modules can recognize the event.
await client.disconnect();
```

You can log events to console with `client.logToConsole`. Use this with `client.logErisEvents` to log Eris events to console.
```js
/**
 * Log events to console.
 * @param logLevel The level to log at.
 * @param excludeModules The modules to exclude
 */
client.logToConsole(logLevel: 'debug' | 'info' | 'warn' | 'error' = 'info', excludeModules: string[] = [])

/** Examples */
client.logToConsole('debug')                     // For development
client.logToConsole('info', ['some_dev_module']) // For production
```