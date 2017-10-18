#### 以下是测试代码
```
import  json, urllib2



tel = "+8613588888887"
def GetVerCode():
    try:
        data = {"tel":tel, "type":1}
    
        headers = {'Content-Type': 'application/json', "X-CMD":10000}
        request = urllib2.Request(url="http://47.92.88.171:6666"+"/qm/v1/user", headers=headers, data=json.dumps(data))
        response = urllib2.urlopen(request)
        body = response.read()
        print body 
       

    except urllib2.HTTPError, e:
        print e.code, e.reason
        return ""
    except urllib2.URLError, e:
        print e.reason
        return ""
    except Exception, e:
        print "Other Exception", e
        return ""

def Reg():
    try:
        data = {    "tel":tel,
       "passwdmd5":"6125a5e1fd92aa2a9753881c8288b606",
       "vercode":"1134",
        "nick_name":"heelo tree"
        }
    
        headers = {'Content-Type': 'application/json', "X-CMD":10001}
        request = urllib2.Request(url="http://47.92.88.171:6666"+"/qm/v1/user", headers=headers, data=json.dumps(data))
        response = urllib2.urlopen(request)
        body = response.read()
        print body 
       

    except urllib2.HTTPError, e:
        print e.code, e.reason
        return ""
    except urllib2.URLError, e:
        print e.reason
        return ""
    except Exception, e:
        print "Other Exception", e
        return ""

      


def Login():
    try:
        data = {    "tel":tel,
       "passwdmd5":"6125a5e1fd92aa2a9753881c8288b606",
        }
    
        headers = {'Content-Type': 'application/json', "X-CMD":10002}
        request = urllib2.Request(url="http://47.92.88.171:6666"+"/qm/v1/user", headers=headers, data=json.dumps(data))
        response = urllib2.urlopen(request)
        body = response.read()
        print body 
       

    except urllib2.HTTPError, e:
        print e.code, e.reason
        return ""
    except urllib2.URLError, e:
        print e.reason
        return ""
    except Exception, e:
        print "Other Exception", e
        return ""



if __name__ == "__main__":
    #GetVerCode()
    Reg()
    Login()
    #token = Ver(serial_number)
    #if token and len(token) > 10:
        #VerToken(token)
    #VerByCode(serial_number)
```