首先，当前selenium可以支持IE, Chrome, Firefox浏览器。当前只是调通IE和Chrome两种浏览器。

A. IE浏览器用IEDriver.dll去自动访问浏览器，这个文件放置在C:\Python27\Lib\site-packages\selenium-2.7.0-py2.7.egg\selenium\webdriver\ie\win32。

B. Chrome浏览器用chromedriver.exe去自动访问浏览器,这个文件放置在Chrome这个程序的目录下。

C. Firefox我试了设置profile，但最终没有成功。如果有哪位仁兄调试通过的话，可以跟我分享一下。

下面是程序代码。

