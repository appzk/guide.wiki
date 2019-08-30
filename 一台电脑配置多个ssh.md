
前往文件夹查看 ~/.ssh/

### 生成SSH

创建SSH，执行ssh-keygen -t rsa -C "youremail@example.com"，会在.ssh目录下生成id_rsa、id_rsa.pub两个私钥和公钥。
通过cat ~/.ssh/id_rsa.pub查看公钥，并将公钥整体复制，配置到GitHub等后台。
```
$ cat ~/.ssh/id_rsa.pub
ssh-rsa xxxxxxxxxxxxxxxxxxxxx youremail@example.com
```


### 配置第二个秘钥

    调用生成ssh的命令行，一般都是

    ssh-keygen -o -t rsa -b 4096 -C "second@example.com" enter键后会提示你保存的名称。

```
Generating public/private rsa key pair.
Enter file in which to save the key (/Users/fugang/.ssh/id_rsa): mygitlab
```

         这个必须输入要保存的文件名
![image.png](https://upload-images.jianshu.io/upload_images/65100-a1749c7284f69203.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


### 使用非默认SSH密钥对路径

如果您使用GitLab SSH密钥对的非默认文件路径，则必须配置SSH客户端以找到GitLab专用SSH密钥以连接到GitLab服务器（可能gitlab.com）。

对于当前的终端会话，您可以使用以下命令（other_id_rsa使用私有SSH密钥替换）来执行此操作：

Windows / GNU / Linux / macOS上的Git Bash：
```
eval $(ssh-agent -s)
ssh-add ~/.ssh/other_id_rsa
```
要保留这些设置，您需要将它们保存到配置文件中。对于OpenSSH客户端，这是在~/.ssh/config某些操作系统的文件中配置的。以下是使用自己的SSH密钥的两个示例主机配置：
```
# GitLab.com server
Host gitlab.com
IdentityFile ~/.ssh/config/private-key-filename-01

# Private GitLab server
Host gitlab.company.com
IdentityFile ~/.ssh/config/private-key-filename
```
config
```

# GitLab.com server
Host gitlab.com
IdentityFile ~/.ssh/mygitlab


# Private Github server
Host github.com
IdentityFile ~/.ssh/github
```

### 免密登录
```
ssh-add -K /Users/fugang/.ssh/mygitlab
```
```
Enter passphrase for /Users/fugang/.ssh/mygitlab:
Identity added: /Users/fugang/.ssh/mygitlab (lncyfug@126.com)
```
### 检验ssh是否配置成功

例如：ssh -T git@gitlab.com  如果你取了gitlab的话，那你的检测命令行就应该写成ssh -T git@gitlab，一般建议和HostName保持一致。

如果检测成功，输出了你的名字，代表配置成功。
```
Welcome to GitLab, @username! message.
```

