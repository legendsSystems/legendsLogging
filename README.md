# 🏙️ LegendsLogging - Advanced FiveM Logging System

A comprehensive, multi-destination logging system for FiveM servers with smart routing, enhanced player tracking, and modern integrations.

## ✨ Features

- 🎯 **Smart Routing System** - Priority events automatically route to configured destinations
- 👤 **Enhanced Player Tracking** - Automatic QBCore integration with character names, citizen IDs, jobs, gangs
- 🔄 **Multiple Logger Support** - Discord, FiveManage, NTFY, Enhanced HTTP (Graylog/GELF, Datadog, Loki), File
- 🛡️ **Anti-Loop Protection** - Prevents recursive logging scenarios
- 📊 **Rich Discord Embeds** - Beautiful, informative Discord messages with emojis and fields
- 🎮 **QBCore Integration** - Seamless integration with existing QB logs
- 💪 **Export Functions** - Easy-to-use exports for external scripts
- 🔧 **Highly Configurable** - Granular control over all logging aspects

## 📦 Installation

1. Place the `legendsLogging` resource in your `resources` folder
2. Add `ensure legendsLogging` to your server.cfg
3. Configure the settings in `server/config.lua`
4. Restart your server

## ⚙️ Configuration

### Required FiveM Convars

LegendsLogging uses several FiveM convars for configuration. Add these to your `server.cfg`:

#### **Core Server Settings** (Optional)
```cfg
# Server identification (used by all loggers) - OPTIONAL
# If not set, defaults to the server's hostname
set sv_projectName "Your Server Name"
```

#### **FiveManage Logger**
```cfg
# FiveManage API configuration
set FIVEMANAGE_LOGS_API_KEY "your-fivemanage-api-key"
set WEBPOINT "https://api.fivemanage.com/api/logs/batch"
```

#### **NTFY Notifications**
```cfg
# NTFY push notification service
set NTFY_URL "https://ntfy.sh"                    # Your NTFY server URL
set NTFY_CHANNEL "legendsLogging"                     # Topic/channel name
set NTFY_LEVEL "2"                                # Default priority level (1-5)
```

#### **Enhanced HTTP Logger (Graylog/GELF, Datadog, Loki)**
```cfg
# Enhanced HTTP logger supporting multiple systems
set WEBPOINT "https://your-endpoint.com"          # HTTP endpoint URL
set HTTP_LOGS_API_KEY "your-api-key"             # API key for authentication
set LOG_SYSTEM "graylog"                          # Log system: graylog, datadog, loki, generic

# System-specific configuration
# For Graylog (GELF)
set GRAYLOG_FACILITY "fivem"                      # Graylog facility name

# For Datadog
set DATADOG_SITE "datadoghq.com"                  # Datadog site
set DATADOG_SERVICE "fivem-server"                # Service name

# For Loki
set LOKI_JOB "fivem"                              # Loki job label
set LOKI_INSTANCE "server-01"                     # Loki instance label

# Optional settings
set HTTP_LOGS_TIMEOUT "5000"                      # Request timeout (ms)
set HTTP_LOGS_MAX_RETRIES "3"                     # Max retry attempts
set HTTP_LOGS_BUFFER_TIMEOUT "500"                # Buffer timeout (ms)
set HTTP_LOGS_TLS "true"                          # Enable TLS
```

#### **File Logger**
```cfg
# File-based logging configuration
set FILE_LOG_PATH "logs/legends.log"              # Log file path
set FILE_LOG_MAX_SIZE "10485760"                  # Max file size in bytes (10MB default)
set FILE_LOG_ROTATION "1"                         # Enable log rotation (1=yes, 0=no)
```

### Basic Service Configuration

```lua
-- External Service Configuration
Config.FiveManageEnabled = true      -- Enable FiveManage logging
Config.ntfyEnabled = true           -- Enable NTFY notifications
Config.HTTPEnabled = false          -- Enable Enhanced HTTP logger (Graylog/GELF, Datadog, Loki)
Config.FileEnabled = false          -- Enable file logging

-- System Features
Config.QbLogsRedirect = true        -- Redirect QB logs through LegendsLogging
Config.ListenerEnabled = true       -- Console listener for errors/warnings
Config.ChatListenerEnabled = true   -- Chat command listener
Config.SmartErrorHandling = true    -- Priority event system
```

### Smart Routing (Priority Events Only)

```lua
Config.SmartRouting = {
    console = false,     -- Show priority events in console
    discord = true,      -- Send priority events to Discord
    file = true,         -- Log priority events to file
    gelf = false,        -- Send priority events to GELF/HTTP logger
    fivemanage = true,   -- Send priority events to FiveManage
    ntfy = true,         -- Send priority events to NTFY
}
```

### Priority Events Configuration

```lua
Config.PriorityEvents = {
    "playerConnecting",
    "playerDropped", 
    "chatMessage",
    "adminAction",
    "serverError",
    "resourceStarting",
    "resourceStopped",
    "playerDied",
    "vehicleExplosion",
}
```

### Discord Configuration

```lua
Config.DiscordWebhook = "your_webhook_here"

Config.Webhooks = {
    ["default"] = "your_default_webhook",
    ["admin"] = "your_admin_webhook", 
    ["anticheat"] = "your_anticheat_webhook",
    ["banking"] = "your_banking_webhook",
    -- Add more specific webhooks as needed
}
```

### NTFY Configuration

```lua
Config.NtfyURL = "https://ntfy.sh"  -- Your NTFY server URL
Config.NtfyChannel = "legendsLogging"   -- Channel/topic name
```

## 🚀 Usage for External Scripts

### Simple Logging

```lua
-- Basic log levels
exports.legendsLogging:info("Player completed mission")
exports.legendsLogging:warn("Low fuel warning detected")
exports.legendsLogging:error("Database connection failed")
exports.legendsLogging:debug("Debug information")
exports.legendsLogging:trace("Detailed trace data")
```

### Player-Specific Logging (Recommended)

```lua
-- Automatic player data inclusion (name, character, citizen ID, job, etc.)
exports.legendsLogging:logPlayer(
    "info",                          -- Log level
    "Player purchased vehicle",      -- Message
    source,                         -- Player source ID
    nil,                           -- Target player (optional)
    "vehiclePurchase"              -- Event name
)

-- Example with both source and target players
exports.legendsLogging:logPlayer(
    "warn",
    "Player attempted robbery",
    robberId,       -- Source player
    victimId,       -- Target player  
    "robbery"
)
```

### Priority Events

```lua
-- For critical events that need immediate attention
exports.legendsLogging:sendPriority(
    "adminAction",                   -- Event name (must be in Config.PriorityEvents)
    "Admin banned player for hacking", -- Message
    "warn",                         -- Log level
    true,                          -- Alert/tag everyone
    adminSource,                   -- Admin player source
    targetSource                   -- Target player source
)
```

### Advanced Custom Logging

```lua
-- For complex scenarios with custom data
local route = exports.legendsLogging

route.send({
    content = "Business transaction completed",
    level = "info",
    event = "businessTransaction",
    playerSource = source,
    coords = GetEntityCoords(GetPlayerPed(source)),
    amount = 5000,
    item = "weapon_pistol",
    vehicle = "adder",
    webhook = "banking",  -- Use specific webhook
    destinations = { "discord", "fivemanage" }
})
```

## 📋 Complete Examples

### Vehicle Purchase Script

```lua
RegisterNetEvent("myScript:vehiclePurchased")
AddEventHandler("myScript:vehiclePurchased", function(vehicleData)
    local src = source
    local Player = QBCore.Functions.GetPlayer(src)
    
    if Player then
        exports.legendsLogging:logPlayer(
            "info",
            string.format("Purchased %s for $%s", vehicleData.model, vehicleData.price),
            src,
            nil,
            "vehiclePurchase"
        )
    end
end)
```

### Admin Action Script

```lua
RegisterCommand("ban", function(source, args)
    local src = source
    local targetId = tonumber(args[1])
    local reason = table.concat(args, " ", 2)
    
    -- Your ban logic here
    
    -- Log the admin action as priority
    exports.legendsLogging:sendPriority(
        "adminAction",
        string.format("Admin banned player %d for: %s", targetId, reason),
        "warn",
        true,  -- Alert everyone
        src,   -- Admin source
        targetId -- Target player
    )
end, true)
```

### Error Handling

```lua
-- In any script where you want to log errors
function MyFunction()
    local success, result = pcall(function()
        -- Your code here
        return SomeRiskyOperation()
    end)
    
    if not success then
        exports.legendsLogging:error("MyFunction failed: " .. tostring(result))
    end
    
    return success, result
end
```

## 🎯 Logger Features

### Discord Logger
- 🎨 Rich embeds with color coding
- 😀 Emoji indicators for log levels
- 👤 Automatic player data fields
- 📍 Location coordinates
- 💰 Transaction amounts and item context
- 🎯 Smart webhook routing

### FiveManage Logger
- 📊 Enhanced metadata columns
- 👤 Player name, character name, citizen ID
- 💼 Job and gang information
- 🆔 Steam, Discord, License identifiers
- 📍 Coordinate tracking
- 🎯 Target player information

### NTFY Logger
- 📱 Mobile push notifications
- 🎨 Rich markdown formatting
- ⏰ Timestamps and server info
- 🏷️ Smart tagging system
- 🔗 Click actions and attachments support

## 🔧 Advanced Configuration

### Error Level Escalation

```lua
Config.ErrorEscalation = {
    ["serverError"] = "error",
    ["resourceStopped"] = "warn", 
    ["playerDropped"] = "warn",
    ["adminAction"] = "warn",
}
```

### Custom Ignore Patterns (Console Listener)

The console listener automatically filters out spam and prevents loops. You can modify the patterns in `server/listeners.lua`:

```lua
local ignorePatterns = {
    "LegendsLogging",                    -- Ignore our own logs
    "legendsLogging",                    -- Resource name variations
    "script:legendsLogging",             -- Script messages
    "mapmanager",                    -- Map manager spam
    "sessionmanager",                -- Session manager
    -- Add your own patterns here
}
```

## 🛠️ Testing Commands

LegendsLogging includes built-in test commands for development:

```
test-loggers     - Test all logger functionality
test-exports     - Test export functions
test-ntfy        - Test NTFY notifications
test-fivemanage  - Test FiveManage logging
test-discord     - Test Discord webhooks
test-priority    - Test priority event system
```

## 🔍 Troubleshooting

### Common Issues

1. **Discord not working**: Check webhook URL in config
2. **NTFY not working**: Verify NTFY URL and channel configuration
3. **FiveManage not working**: Check API key and SDK availability
4. **Recursive loops**: The system has anti-loop protection, but ensure external scripts don't trigger loops

### Convar Configuration Issues

If you see errors like these in your console, check your convar configuration:

```
[LegendsLogging:NTFY] ERROR: NTFY_URL convar not configured
[LegendsLogging:FiveManage] ERROR: FIVEMANAGE_LOGS_API_KEY convar not configured
[LegendsLogging:HTTP] ERROR: HTTP_LOGS_API_KEY convar not configured
[LegendsLogging:HTTP] ERROR: HTTP webpoint convar not configured
```

**Solutions:**
- **NTFY Issues**: Ensure `NTFY_URL` and `NTFY_CHANNEL` are set in server.cfg
- **FiveManage Issues**: Set `FIVEMANAGE_LOGS_API_KEY` and `WEBPOINT` in server.cfg
- **HTTP Issues**: Set `HTTP_LOGS_API_KEY` and verify `WEBPOINT` URL
- **Enhanced HTTP Issues**: Set `WEBPOINT` and `LOG_SYSTEM` convars (see HTTP Logger section)
- **General**: `sv_projectName` is optional (defaults to server hostname)

### Convar Validation

You can test your convar configuration using:

```
# In server console
getvar sv_projectName           # Optional
getvar FIVEMANAGE_LOGS_API_KEY  
getvar WEBPOINT
getvar NTFY_URL
getvar NTFY_CHANNEL
getvar LOG_SYSTEM
getvar HTTP_LOGS_API_KEY
```

All loggers will automatically validate their required convars on startup and provide specific error messages if any are missing.

### Debug Mode

Enable debug mode for detailed logging:

```lua
Config.DebugEnabled = true
```

### Checking Service Status

The system logs enabled services on startup:

```
[LegendsLogging] Enabled Services: FiveManage, Ntfy, Discord
[LegendsLogging] Priority Events: 9 configured
```

## 📝 Best Practices

1. **Use `logPlayer()` for player events** - Automatically includes rich player data
2. **Use `sendPriority()` for critical events** - Routes to all configured destinations
3. **Choose appropriate log levels** - `trace`/`debug` for development, `info`/`warn`/`error` for production
4. **Include context data** - Player sources, coordinates, amounts, items when available
5. **Use specific webhooks** - Route different event types to different Discord channels
6. **Monitor performance** - The system includes rate limiting and circuit breakers

## 📄 License

This resource is part of the legendsSystems FiveM server project.

## 🤝 Support

For support and issues, contact the legendsSystems development team.

---

**legendsSystems - Where legends are born** 🏙️✨
