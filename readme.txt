=== Variable Font Sampler ===
Contributors: mitradranirban
Tags: fonts, font preview, variable font, font foundry. fontsampler
Requires at least: 5.7
Tested up to: 7.2
Requires PHP: 7.0
Stable tag: 1.1.1
License: GPLv3 or later 
License URI: https://www.gnu.org/licenses/gpl-3.0.en.html

Show your variable font in your wordpress site with user determined preview text and slider for weight, width, and font size 

== Demo site ==

<a href="https://fontsampler.atipra.in">Fontsampler Demo Site</a> 

== Plugin site ==

Visit the <a href="https://github.com/mitradranirban/variable-font-sampler">plugin GitHub page</a>

== Key Features ==

1.  <b>Shortcode Support</b>: Use `[varifosa_font_sampler]` with customizable parameters
    
2.  <b>Interactive Controls</b>: Sliders for font size, weight, width, and text input
    
3.  <b>Responsive Design</b>: Mobile-friendly interface
    
4.  <b>Variable Font Support</b>: Specifically designed for variable fonts with multiple axes

5. <b>Font upload support with font name obfuscation</b>: Admin panel for uploading and renaming source font file
    

== Usage: ==

= Basic Shortcode: =

`[varifosa_font_sampler font="https://example.com/font.woff2"]`

= Advanced Shortcode: =

```
[varifosa_font_sampler font="https://example.com/font.woff2" text="Custom sample text" size="48" controls="true"]
``` 


== Features of the Plugin ==


*   <b>Variable Font Controls</b>: Interactive sliders for weight, width, and size
    
*   <b>Custom Text</b>: Users can change the sample text in real-time
    
*   <b>Error Handling</b>: Graceful fallbacks when fonts fail to load
    
*   <b>Responsive</b>: Works well on all device sizes

*   <b>Admin panel</b>: to upload font 

*   <b>Obfuscation of sources</b> to prevent direct download 


== Installation ==

= Install process is quite simple : =

– After getting plugin ZIP file log onto WP admin page.
– Open Plugins >> Add new.
– Click on “Upload plugin” beside top heading.
– Drag and drop plugin zip file.
- Press Install button 
- Activate the plugin 

== Changelog ==
= 1.1.1 (18 December 2026) =
* Added `[varifosa_font_sampler]` prefixed shortcode (retaining `[font_sampler]` for backward compatibility)
* Updated plugin documentation and admin shortcode hint to use `[varifosa_font_sampler]`
= 1.1.0 (18 December 2026) =
* Added admin panel to upload fonts
* Added obfuscation of font source URLs to prevent direct download
* Fixed WordPress Plugin Check security, escaping, i18n, and filesystem compliance issues
* Updated Tested up to 7.2
= 1.0.4 (03 July 2025)=
* Removes all Admin interface code
* Shortcode requires the font attribute; no fallback to defaults. 
= 1.0.3 (03 July 2025) =
* Added Version tag to bust browser cache 
= 1.0.2 (03 July 2025)
* requires php bumped to 7.0 (issue#1)
* load_plugin_textdomain removed (issue#2)
* generic functions prefixed with varifosa_(issue#3)
* files uploaded to uploads folder instead of plugin folder and linked from there (issue#4)
= 1.0.1 (18 June 2025)=
* Corrected escape errors 
= 1.0.0 (17 June 2025) =
* First release 

