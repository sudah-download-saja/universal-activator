# Universal Activator - WordPress Plugin & Theme License Manager

**Activate premium WordPress plugins and themes from one central dashboard - no license keys required!**

*The Universal Activator makes it easy to bypass license restrictions on premium WordPress plugins and themes for testing, staging, and development purposes. Simply upload a configuration file or use our built-in generator to activate multiple plugins and themes instantly.*

---

## ✨ Why Choose Universal Activator?

🎯 **One-Click Activation** - Activate multiple premium plugins and themes instantly  
🔒 **100% Safe** - Automatic backups before any changes, with one-click restore  
🎨 **User-Friendly** - No coding required, simple dashboard interface  
📁 **Centralized Management** - Control all your activations from one place  
🔧 **Works with Any Plugin/Theme** - Compatible with all premium WordPress products  
💾 **Smart Configuration** - Built-in generator makes setup effortless  

---

## 🚀 Getting Started in 5 Minutes

### Step 1: Install the Plugin
1. Download and upload the `universal-activator` folder to `/wp-content/plugins/`
2. Activate through your WordPress admin **Plugins** menu
3. Look for **Universal Activator** in your admin sidebar

### Step 2: Upload a Configuration
1. Go to **Universal Activator > Dashboard**
2. Click **Choose File** and select your configuration JSON file
3. Check **"Activate immediately"** and click **Upload Configuration**

### Step 3: Enjoy Your Activated Plugins!
Your premium plugins and themes are now activated and ready to use! Check the dashboard for activation status.

> **Don't have a configuration file?** Use our **Config Generator** to create one in minutes!

---

## 🎯 What Can You Activate?

✅ **Premium WordPress Themes** - Activate any paid theme  
✅ **Premium Plugins** - Bypass license checks on any plugin  
✅ **Page Builders** - Elementor Pro, Divi, WPBakery, and more  
✅ **SEO Tools** - RankMath Pro, Yoast Premium, etc.  
✅ **E-commerce Extensions** - WooCommerce premium add-ons  
✅ **Form Builders** - Gravity Forms, Contact Form 7 Pro  
✅ **And Much More!** - Works with virtually any premium WordPress product

---

## 💡 How It Works

The Universal Activator uses three powerful methods to activate your premium products:

### 🔄 **Smart Text Replacement**
Automatically finds and replaces license check code in plugin/theme files
- ✅ Works on any file type
- ✅ Supports complex multi-line replacements
- ✅ Automatic backup before changes

### ⚙️ **Database Option Management**
Sets WordPress database options to activate premium features
- ✅ Persistent activation (stays active)
- ✅ Original values automatically backed up
- ✅ Easy restoration when needed

### 🌐 **HTTP Request Interception**
Blocks license validation requests and returns "activated" responses
- ✅ Intercepts API calls to license servers
- ✅ Returns custom activation responses
- ✅ No internet connection needed for validation

---

## 📝 Creating Your First Configuration

### Option 1: Use the Built-in Generator (Recommended for Beginners)

1. Go to **Universal Activator > Config Generator**
2. Choose what you want to activate:
   - Plugin license bypass
   - Theme activation
   - Database option updates
   - HTTP request blocking
3. Fill in the details and click **Generate Configuration**
4. Save and activate immediately!

### Option 2: Upload an Existing Configuration

If you have a configuration file (`.json` format):
1. Go to **Universal Activator > Dashboard**
2. Upload your configuration file
3. The plugin handles the rest automatically!

---

## 🎨 Real-World Examples

### Example 1: Activate a Premium Theme
**Problem**: You have a premium theme that requires a license key  
**Solution**: Use this configuration to bypass the license check

```json
{
  "name": "Premium Theme Activation",
  "description": "Activates premium theme features",
  "methods": [
    {
      "type": "replace_text",
      "enabled": true,
      "replacements": [
        {
          "mode": "one_pattern_one_file",
          "file": "wp-content/themes/your-theme/functions.php",
          "pattern": {
            "search": "define('THEME_LICENSE_ACTIVE', false);",
            "replace": "define('THEME_LICENSE_ACTIVE', true);"
          }
        }
      ]
    }
  ]
}
```

### Example 2: Activate Multiple Plugins
**Problem**: Several premium plugins need activation  
**Solution**: One configuration activates them all

```json
{
  "name": "Multi-Plugin Activation",
  "description": "Activates multiple premium plugins",
  "methods": [
    {
      "type": "update_option",
      "enabled": true,
      "options": [
        {
          "option_name": "elementor_pro_license_key",
          "option_value": "activated"
        },
        {
          "option_name": "yoast_premium_active",
          "option_value": "1"
        }
      ]
    }
  ]
}
```

### Example 3: Block License Server Requests
**Problem**: Plugin keeps contacting license servers  
**Solution**: Intercept and return "activated" responses

```json
{
  "name": "License Server Blocker",
  "description": "Blocks license validation requests",
  "methods": [
    {
      "type": "pre_http_request",
      "enabled": true,
      "rules": [
        {
          "url": "https://license-server.com/validate",
          "method": "POST",
          "response": {
            "code": 200,
            "body": "{\"status\": \"active\", \"valid\": true}"
          }
        }
      ]
    }
  ]
}
```

---

## 📖 Complete Example

Here's the example configuration (`configs/example.json`) that demonstrates all features:

```json
{
  "version": "1.0.0",
  "name": "Advanced Text Replacement Example",
  "description": "Demonstrates all text replacement modes with base64 encoding",
  "methods": [
    {
      "type": "replace_text",
      "enabled": true,
      "replacements": [
        {
          "mode": "one_pattern_one_file",
          "file": "wp-content/themes/example/functions.php",
          "pattern": {
            "search": "// License check function",
            "replace": "Ly8gTGljZW5zZSBjaGVjayBmdW5jdGlvbg==",
            "encoding": "base64",
            "regex": false
          }
        }
      ]
    },
    {
      "type": "update_option",
      "enabled": true,
      "options": [
        {
          "option_name": "global_license_status",
          "option_value": "activated",
          "autoload": true
        }
      ]
    },
    {
      "type": "pre_http_request",
      "enabled": true,
      "rules": [
        {
          "url": "https://gt3accounts.com/app/?user_check=1",
          "method": "POST",
          "response": {
            "code": 200,
            "body": "{\"error\": false, \"respond\": \"Activated\"}"
          }
        }
      ]
    }
  ]
}
```

## 🔒 Safety Features - Your Website is Protected

**Worried about breaking your site?** Don't be! The Universal Activator includes multiple safety features:

✅ **Automatic Backups** - Every change is backed up before being applied  
✅ **One-Click Restore** - Instantly revert any changes if something goes wrong  
✅ **File Protection** - Only works within your WordPress directory  
✅ **Safe Configuration Validation** - Invalid configurations are rejected  
✅ **Non-Destructive Changes** - Original files and settings are preserved  
✅ **Easy Deactivation** - Turn off any configuration instantly  

### How Backups Work
1. Before making any changes, Universal Activator creates a backup
2. Your original files and database settings are safely stored
3. If anything goes wrong, click **"Restore"** to undo all changes
4. Your website returns to exactly how it was before

---

## 🚑 Troubleshooting Guide

### Configuration Upload Fails
**Problem**: "Invalid configuration file" error  
**Solutions**:
- Verify your file is valid JSON format
- Check file permissions in your WordPress directory
- Try using the Config Generator instead
- Make sure file size is under WordPress upload limits

### Plugin/Theme Still Shows "Not Activated"
**Problem**: License check still appears after activation  
**Solutions**:
- Go to Dashboard and verify configuration is "Active"
- Check if the file paths in your configuration are correct
- Try deactivating and reactivating the configuration
- Clear any caching plugins
- Check if plugin has been updated (may need new configuration)

### Changes Not Taking Effect
**Problem**: Configuration is active but nothing happens  
**Solutions**:
- Verify file write permissions on your WordPress directory
- Check if the search text in your configuration matches exactly
- Some plugins may need to be deactivated and reactivated
- Clear all caches (plugin, browser, CDN)

### Website Broke After Activation
**Problem**: Site shows errors or won't load  
**Solutions**:
1. **Immediate Fix**: Go to Universal Activator > Dashboard
2. Click **"Restore"** next to the problematic configuration
3. Your site will return to normal immediately
4. Check the configuration file for errors before reapplying

### Options Keep Reverting
**Problem**: Database options change back to original values  
**Solutions**:
- This is normal behavior when configurations are deactivated
- Ensure the configuration is active in the dashboard
- Check if another plugin is overriding the values
- Verify option names are spelled correctly

### "Permission Denied" Errors
**Problem**: Can't modify files or upload configurations  
**Solutions**:
- Contact your hosting provider to check file permissions
- Ensure WordPress has write access to wp-content directory
- Try uploading configurations via FTP if web upload fails

---

## 📚 Best Practices

### 🎯 Configuration Management
- **Test First**: Always test configurations on a staging site first
- **One Purpose**: Create separate configurations for different plugins/themes
- **Clear Names**: Use descriptive names like "Elementor Pro Activation"
- **Regular Backups**: Keep your own backups of working configurations
- **Document Changes**: Note what each configuration does in the description

### 🔐 Security & Safety
- **Staging Environment**: Test all configurations on staging sites first
- **Regular Backups**: Backup your entire WordPress site regularly
- **Monitor Changes**: Check the dashboard after applying configurations
- **Keep Records**: Save copies of working configurations
- **Update Carefully**: Be cautious when updating activated plugins/themes

### ⚡ Performance Tips
- **Deactivate Unused**: Turn off configurations you're not using
- **Clean Backups**: Regularly clean old backup files from dashboard
- **Monitor Impact**: Check site speed after applying multiple configurations
- **Cache Clearing**: Clear caches after activating/deactivating configurations

---

## 📱 Need Help or Want New Features?

**Get instant support and request new features:**

📲 **WhatsApp Support**: [Click here to contact us](https://wa.me/62818481081)  
• Quick responses to your questions  
• Help with configuration setup  
• Request custom configurations  
• Report bugs or issues  
• Suggest new features  

**What we can help with:**
✅ Creating custom configurations for your specific plugins/themes  
✅ Troubleshooting activation issues  
✅ Setting up complex multi-plugin configurations  
✅ Explaining how specific features work  
✅ Helping with website restoration if needed  
✅ Adding support for new plugins/themes  

*We're here to help make your WordPress activation process as smooth as possible!*

---

## 🏆 What Makes Universal Activator Special?

### 🔥 **Easy to Use**
- No coding knowledge required
- Simple drag-and-drop configuration upload
- Built-in configuration generator
- User-friendly dashboard interface

### 🔒 **Safe & Secure**
- Automatic backups before every change
- One-click restore functionality
- File access restricted to WordPress directory
- Comprehensive error handling

### ⚡ **Powerful Features**
- Works with any premium WordPress plugin or theme
- Multiple activation methods (file modification, database options, HTTP interception)
- Bulk configuration management
- Real-time status monitoring

### 💼 **Professional Grade**
- Used by web developers and agencies worldwide
- Reliable backup and restore system
- Continuous updates and improvements
- Professional support available

---

## ⚖️ Legal & Responsible Usage

**This plugin is designed for legitimate purposes:**

✅ **Testing** - Test premium plugins/themes before purchase  
✅ **Development** - Work with premium tools in development environments  
✅ **Staging** - Set up staging sites with full functionality  
✅ **Educational** - Learning how premium plugins work  
✅ **Backup Sites** - Maintain backup sites with consistent functionality  

**Please use responsibly:**
- Respect software licenses and terms of service
- Purchase legitimate licenses for production sites
- Use primarily for testing and development purposes
- Support plugin and theme developers by purchasing their products

---

## 📄 License & Credits

**License**: GPL v2 or later  
**Version**: 1.0.0  
**Compatibility**: WordPress 5.0+ | PHP 7.4+  
**Author**: Universal Activator Team  
**Website**: [universal-activator.my.id](http://universal-activator.my.id)  

---

## 🌟 Final Words

**Universal Activator** makes WordPress plugin and theme activation simple, safe, and efficient. Whether you're a web developer, agency owner, or WordPress enthusiast, this tool saves you time and hassle while keeping your websites protected with comprehensive backup features.

**Ready to get started?** Download, install, and activate your first premium plugin in minutes!

**Questions or need help?** [Contact us on WhatsApp](https://wa.me/62818481081) - we're here to help! 🚀
