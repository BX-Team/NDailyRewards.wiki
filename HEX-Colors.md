Since of NDailyRewards 2.0 release, the plugin has support for HEX colors. Here is a detailed description of how to use it in the `config.yml` and `messages.yml`

**⚠ NOTE: To use this feature, the server version must be 1.16+, as support for HEX colors was added in version 1.16**

## Using HEX colors
Plugin uses default HEX format. For example - `#1e2257`. You can use [this](https://colorpicker.me) website to pick HEX colors.

For example, how to use it in plugin config:
![image](https://github.com/BX-Team/NDailyRewards/assets/76615486/d4f4aa9f-4593-4837-896f-4c220ac5bfff)

You can combine default [Minecraft color codes](https://minecraft.tools/en/color-code.php) with HEX colors.

## Gradient color effect
Also you can use gradient text style, like this:
![image](https://github.com/BX-Team/NDailyRewards/assets/76615486/d85eb03b-edfc-4b8e-9827-06b11e6a1731)

We used [this](https://rgb.birdflop.com) website to create gradient effect. You need to remove `&` to create normal gradient effect:

Website output: `&#084cfb[&#1559fbD&#2166fba&#2e73fbi&#3b7ffcl&#478cfcy &#5499fcR&#61a6fce&#6eb3fcw&#7ac0fca&#87ccfdr&#94d9fdd&#a0e6fds&#adf3fd]`

Plugin input: `#084cfb[#1559fbD#2166fba#2e73fbi#3b7ffcl#478cfcy #5499fcR#61a6fce#6eb3fcw#7ac0fca#87ccfdr#94d9fdd#a0e6fds#adf3fd]`