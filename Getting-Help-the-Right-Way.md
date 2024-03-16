If you have a question or a bug to report, this page guides you on how to get the quickest and most efficient response.

# Where To Get Help

 **To get the official support given by developers**, [open a ticket on GitHub](https://github.com/staxzs/PlebTrolls-public/issuess).

## Reading Stack Traces

> Stack traces are essential to allow you to see where exactly the problem lies. Make sure you always check your startup log and console for any errors when having issues. Paste the entire error log to [pastebin.com](pastebin.com).

When having that annoying error popping in your console, something went unexpected. To protect your data, the plugin rather shuts itself down than corrupting configuration files.

**The key to understanding stack traces is to read them**. For some people, this is a matter of course, but sometimes (oftentimes) I receive issues that could easily be solved by just reading the error itself.

Many times it will tell what you need to do. Here, for example, settings contain a value that cannot be set (in this very case you need to specify a number, not a boolean (true or false value indicating a yes, or a no)). I recommend checking the file content on [this website](http://yaml-online-parser.appspot.com/). 

Other times it might be something else; take a bit of time to read and try to understand the error stack before posting issues. Also, make sure your Java version and server version meet minimum requirements, see [Compatibility](Compatibility).

## Making A New Issue

Please let us know the following:

1. Your server version (if unsure, paste the content of /version command).
2. How to reproduce. When does the bug occur?
3. **Any error logs or stack traces** (this is critical).
4. Are there any other plugins whose functions can interfere? PerWorldInventory/CreativeControl etc.?
5. Include sections from your settings files that you have changed and believe might cause the issue.

Then simply do "/plebtrolls debug" command, grab the newly created ZIP file from your PlebTrolls folder and drop it into your issue box. It will upload it automatically. If not, use uploadfiles.io to upload it.

> Finally, please be patient and give us 1-5 days to get back to you. We're a tiny team and code as hobby, not as a job.