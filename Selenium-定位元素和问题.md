一.定位元素

1.用id/name/tag/link text/class name定位元素

  find_element_by_id&find_elements_by_id
  
  find_element_by_name&find_elements_by_name
 
  find_element_by_link_text&find_elements_by_link_text

  find_element_by_partial_link_text&find_elements_by_partial_link_text

  find_element_by_tag_name&find_elements_by_tag_name

  find_element_by_class_name&find_elements_by_class_name

2.用css定位元素
   
  find_element_by_css_selector&find_elements_by_css_selector

3.用xpath定位元素

  find_element_by_xpath&find_elements_by_xpath

二.Troubleshooting

1.问题： readonly element没有办法click,send_keys

  用A方法可以临时解决不可以输入的问题，但如果click提交按钮，值有被置为‘’，用B方法可以彻底解决不可以输入值的问题。

  解决方法

  A.
  #execute javascript
  js="$(\"input[id='parentName']\").removeAttr('readonly');$(\"input[id='parentName']\").attr('value','%s');"%(cases['parentName'])
  self.driver.driver.execute_script(js)

  B.
  try: 
        self.driver.driver.find_element_by_id('parentName').click()
    except Exception as e:
        self.logger.error(u"%s : 点击%s失败！Message: element is readonly, so no click's attribute."%(cases['TestCase'],cases['menuName']))        