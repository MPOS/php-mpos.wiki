# Overview

When I started developing MPOS I wanted to make sure that pool operators have complete freedom over the template used on the front end. I could say this was the main reason, but to be honest: I am really bad with web design. Since I am unable to work on projects that combine PHP and HTML code, I used an old framework of mine that is using Smarty Templates. It turned out to work really well when migrating the old mmcfe theme over, I decided to stick with it.

Adding your own custom templates to MPOS is pretty easy and can be done in two ways: file based templates or SQL based templates.

# File based templates

Creating your own template, or just copying the original one and customize it, is pretty straight forward:

1. Create folders for your template in `site_assets` and `templates`
2. Create a master template file
3. Create templates for all pages (or start with imported default files)

You can always use the existing template as a reference. If you don't want to use certain data on them, just leave it out from the `tpl` version you are creating.

I highly recommend turning on PHP errors to the browser. This will allow for easier error spotting than having top check a logfile!

# SQL based templates

Thanks to a very active community member, MPOS is now supporting SQL based templates! You can simply change default templates supplied by MPOS through the administration panel. The file based version is displayed in the bottom text area and can be copied into the SQL based one. Then you are free to change things around to match your style.

Ensure you activate your SQL template before closing the page. It will not change unless you activated your new content!

# Summary

As you can see, it's pretty easy to start your own look and feel. If you have created a theme from scratch, please let me know so I can add it to a list of pools running their own customizations!