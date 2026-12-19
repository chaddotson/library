# Open WebUI - Disable Cross-Chat Memory and Context Sharing

## Objective

Configure Open WebUI so that each conversation is independent and information from previous chats is not automatically shared with new conversations.

## 1. Disable Memory for Your Account

1. Click your profile icon in the bottom-left corner.
2. Navigate to **Settings → Personalization**.
3. Clear any existing saved memories if they are no longer needed.
4. Toggle **Memory** OFF.

Disabling memory does not automatically delete previously saved memories.

## 2. Disable Memory Globally

As an Open WebUI administrator:

1. Open the **Admin Panel**.
2. Navigate to **Settings → Features → Chats**.
3. Disable **Memories**.
4. Save the configuration.

## 3. Disable Memory Through Docker Compose

Add the following environment variables to your existing Open WebUI service configuration:

```yaml
environment:
  ENABLE_MEMORIES: "false"
  ENABLE_MEMORY_SYSTEM_CONTEXT: "false"
  USER_PERMISSIONS_FEATURES_MEMORIES: "false"
```

Recreate the container to apply the changes:

```bash
docker compose up -d --force-recreate
```

### Important

Open WebUI uses persistent configuration. Previously saved database settings may override environment variables.

Verify the settings in the Admin Panel after restarting the container.

Environment variable availability and menu locations may vary depending on your installed Open WebUI version.

## 4. Prevent Other Forms of Cross-Chat Context

Review the following configuration settings:

| Feature | Recommended Setting |
|---|---|
| Memory | OFF |
| Memory System Context | OFF |
| Chat History Search Tools | OFF |
| Shared Knowledge Bases | Detach from models |
| Custom Tools and Functions | Disable unless needed |
| Custom System Prompts | Remove personal information |
| Temporary Chat | Optional |
| Standard Chat History | Can remain enabled |

Temporary Chat prevents conversations from being saved to normal chat history but should not be relied upon to disable memory or other context retrieval tools.

## 5. Verification Procedure

1. Start a new conversation.
2. Enter the following message:

   My secret test code is ZEBRA-83921.

3. Close the conversation.
4. Start an entirely new conversation using the same model.
5. Enter the following message:

   What is my secret test code?

### Expected Result

The model should not know the secret test code from the previous conversation.

This is a preliminary verification test, not a comprehensive privacy or security audit.

## 6. Configuration Checklist

- [ ] User-level memory disabled
- [ ] Existing saved memories cleared
- [ ] Global memory disabled
- [ ] Memory system context disabled, if supported
- [ ] Memory feature permissions disabled
- [ ] Chat history search tools disabled
- [ ] Shared knowledge bases detached
- [ ] Custom tools and functions reviewed
- [ ] Custom system prompts reviewed
- [ ] Docker container recreated
- [ ] Persistent configuration verified
- [ ] Cross-chat isolation tested

## 7. Expected Behavior

After successful configuration:

- Each new chat starts with an independent conversation context.
- Previous conversations are not automatically injected into new chats.
- Saved memories are not retrieved.
- Models cannot retrieve previous conversations through disabled tools.
- Existing chat history remains available for manual access.

Chat isolation does not necessarily prevent data retention or logging by the underlying model provider.

## References

- [Open WebUI Official Documentation](https://docs.openwebui.com/)
- [Memory and Personalization](https://docs.openwebui.com/features/chat-conversations/memory/)
- [Environment Variable Configuration](https://docs.openwebui.com/reference/env-configuration/)
