1. 起drop的iuuse： Exception: Ais properties configuration error.
解决办法：是wordServer挂盘没挂上，或者文件夹属性，或者mapping没做对。

2. Drop Regenerate之后没反应：之前regenerate之后没有退出帐户，需要重新login

3. 起drop的iuuse：
2017-01-16 15:52:56 INFO [Line: 80] -- Drop files generated done, next push them to WS.
2017-01-16 15:53:01 ERROR [Line: 218] -- Traceback (most recent call last):
File "/usr/local/lib/python2.7/dist-packages/celery/app/trace.py", line 240, in trace_task
R = retval = fun(*args, **kwargs)
File "/usr/local/lib/python2.7/dist-packages/celery/app/trace.py", line 438, in __protected_call__
return self.run(*args, **kwargs)
File "/var/www/g11nRepository/l10n/tasks/drop_generation.py", line 178, in run
project_group = createProjectGroup(wsclient, name, description, project_workgroup, locales, assets, workflow)
File "/var/www/g11nRepository/l10n/worldServerAPI/worldserver.py", line 281, in createProjectGroup
project_group=wsclient.service().createProjectGroup2_(wsclient.get_token(), name, description, workgroup,locales, assets, workflow )
File "/usr/local/lib/python2.7/dist-packages/suds/client.py", line 542, in __call__
return client.invoke(args, kwargs)
File "/usr/local/lib/python2.7/dist-packages/suds/client.py", line 602, in invoke
result = self.send(soapenv)
File "/usr/local/lib/python2.7/dist-packages/suds/client.py", line 649, in send
result = self.failed(binding, e)
File "/usr/local/lib/python2.7/dist-packages/suds/client.py", line 702, in failed
r, p = binding.get_fault(reply)
File "/usr/local/lib/python2.7/dist-packages/suds/bindings/binding.py", line 265, in get_fault
raise WebFault(p, faultroot)
WebFault: Server raised fault: 'java.lang.ArrayIndexOutOfBoundsException: 0'
2017-01-16 15:53:01 ERROR [Line: 219] -- Preparing translation drop failed!
解决办法：查看WS上的配置（如1）

4. 乱码占的字节比普通字符多