# About plugin

This plugin is just my playing with e107 preferences and testing their limits.

It translates e107 with GTranslate plugin, that uses Google Translate automatic translation service to translate e107 site with Google power and make it multilingual.  You can find more information: https://gtranslate.io/

e107 plugin uses a free version only that you can find on the [Website Translator Widget](https://gtranslate.io/website-translator-widget) page.

# Preferences

## **General**

Displayed options depend on selected type of widget.

![image](https://github.com/user-attachments/assets/9b52730a-6d56-407a-b673-ecfbc986c81f)

![image](https://github.com/user-attachments/assets/03bdf2c1-6ae4-4991-96d8-82af94f682a5)

etc.

It is possible that I missed to hide some options, just report this (compare with official widget)

## **CDN / Local Tab**

![image](https://github.com/user-attachments/assets/eb3631b9-1751-43ce-9aea-43d8407f4725)

Url structure is not offered in free services version.

Flags are always loaded from the local folder. 

## **Languages Tab**

**Translate from** is disabled, it is set by Frontend language of your site (value of CORE_LC from languages files)

**Translate to** - select desired translations
Note: if something fails with settings on frontend, all available languages are displayed

**Native Language Names** 
ON:

![image](https://github.com/user-attachments/assets/04a09ad5-5850-4cdd-85f5-d85e637238db)

OFF:

![image](https://github.com/user-attachments/assets/3e7f8ff7-edc1-46a7-892b-9eae6f35d476)

**Auto switch to browser language**: ON/OFF

**Configuration screen:**

![image](https://github.com/user-attachments/assets/a3b6cd86-1205-484c-8975-aa9c3fc7ff32)


# How to use it

- shortcode {GTRANSLATE} in your theme (f.e. theme.html). 

- shortcode menu for inserting this shortcode in Menu manager (not core solution)

- create new Menu and insert content there. Select menu template (core solution). Result depends on your theme.


