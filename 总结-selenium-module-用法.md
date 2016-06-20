首先，当前selenium可以支持IE, Chrome, Firefox浏览器。当前只是调通IE和Chrome两种浏览器。

A. IE浏览器用IEDriver.dll去自动访问浏览器，这个文件放置在C:\Python27\Lib\site-packages\selenium-2.7.0-py2.7.egg\selenium\webdriver\ie\win32。

B. Chrome浏览器用chromedriver.exe去自动访问浏览器,这个文件放置在Chrome这个程序的目录下。

C. Firefox我试了设置profile，但最终没有成功。如果有哪位仁兄调试通过的话，可以跟我分享一下。终于，找到原因了。是版本不支持。需要update到48版本，就可以了。           

D.Selenium downlowd page. http://selenium-release.storage.googleapis.com/index.html

E.Firefox(46.0.1) support selenium(2.53.1) version

    import unittest
    import os
    import cx_Oracle  
    from selenium import webdriver
    from selenium.webdriver.common.keys import Keys
    
    class webtester:
        def __init__(self,URI,method):
            self.driver = ''
    
            try:
                chromedriver = "C:\Users\Administrator\AppData\Local\Google\Chrome\Application\chromedriver.exe"
                os.environ["webdriver.chrome.driver"] = chromedriver
               
                iedriver = "C:\Program Files (x86)\Internet Explorer\IEDriverServer.exe"
                os.environ["webdriver.ie.driver"] = iedriver    

                if method == 'ie':
                    driver = webdriver.Ie(iedriver)
                    driver.maximize_window()  ###最大化窗口不起作用
                    
                elif method == 'firefox':
                    #driver = webdriver.Firefox()
                    pass
                elif method == 'chrome':
                    driver = webdriver.Chrome(chromedriver)
           
                driver.get(URI)
                self.driver = driver
                self.driver.implicitly_wait(30)
            except:
                self.driver.quit()
                
        def setup(self,screenshot):
    
            assert u"xxx" in self.driver.title
            elem = self.driver.find_element_by_name("username").send_keys("xxxx")
            self.driver.find_element_by_name("password").send_keys("xxx")
    
            btn = self.driver.find_element_by_xpath("//button[@type='button']")
            btn.click()
            btn.submit()
            self.driver.get_screenshot_as_file(screenshot)
    
        def teardown(self):
            self.driver.implicitly_wait(60)
            self.driver.quit()