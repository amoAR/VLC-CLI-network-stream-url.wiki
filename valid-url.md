<h3 align="left">What is valid URL?</h3>

This term is only used for the [subtitle finder](https://github.com/amoAR/VLC-CLI-network-stream-url/wiki) feature. So if you don't use this feature, don't worry about it.
<br />
<br />
<br />

These are options of URL :<br />
    ```
    (protocol - root domain) - title - chapter & episode - quality - (format)
    ```

- title and quality parts can be removed.
- Items outside the parentheses can be moved with each other.

So :

1. must have protocol ---------------> HTTP, HTTPS
2. must have chapter & episode ----> S01E01
3. must have format -----------------> .mkv
<br />
<br />
<br />

**_Example:_**

| URL | Description | Status |
| --- | --- | :---: |
| **http://** netflix.com/S01E01.mkv | HTTP protocol | :heavy_check_mark: |
| **https://** netflix.com/S01E01.mkv | HTTPS protocol | :heavy_check_mark: |
| https:// **Pahe.in** /S01E01.mkv | Different domain | :heavy_check_mark: |
| https:// netflix.com/  **the_name** _S01E01.mkv | Include title | :heavy_check_mark: |
| https:// netflix.com/S01E01_ **720p_BluRay** .mkv | Include quality | :heavy_check_mark: |
| https:// netflix.com/S01E01 **.mp4** | Different foramt | :heavy_check_mark: |
<br />
<br />

* All 3-character video formats are acceptable
* There should be no separator between chapter and episode
* All separator characters are allowed (  - ,     _ ,     .     ,... ) except spaces ( '    ',     %20  )
<br />
<br />
<br />