# -*- coding: utf-8 -*-
"""
Created on Mon Apr 15 16:34:42 2019

@author: DELL
"""

#第三次作业


import sys
import random
status = {"is_login": "error"}
user_now = []


class userLogReg:
    def __init__(self):
        self.userFile = "user2.txt"

 
#登录    
    def userLogin(self,username,password):
        global status
        global user_now
        try:
            f = open(self.userFile,"r",encoding="utf-8")
            for line in f:
                line = line.strip()
                line_list = line.split("#")
                if line_list[0] == username and line_list[1] == password:
                    status = "is_login"
                    
                    user_now = line
                    return True
                elif line_list[0] == username and line_list[1] != password:
                    print("密码错误！！")
            return False
        except IOError:
            return False
        
#退出登录       
    def userlogout(self):
        global status
        global user_now
        quit_login = input("当前用户为【%s】，确定要退出【Y/N】：" % user_now[0])
        if quit_login in ("Y", "y", "yes", "yES", "yeS", "yEs", "YES", "Yes", "YEs"): 
            status = "error"
            user_now = [] 
            print("用户已经安全退出，当前没有用户登录！")
        elif quit_login in ("N", "n", "No", "nO", "NO"):
            print("退出失败")
        else:
            print("请输入与正确选选项！")
            
#注册        
    def userRegister(self,username,password,email):
        with open(self.userFile,"a",encoding="utf-8")as f:
            temp = username + "#" + password + "#" + email + "\n"
            f.write(temp)
            return True
 
#用户名是否重复   
    def user_exist(self,username):
        try:
            with open(self.userFile,"r",encoding="utf-8") as f:
                for line in f:
                    line = line.strip()
                    line_new = line.split("#")
                    if line_new[0] == username:
                        return True
                return False
        except IOError:
            return False
        
#邮箱是否重复       
    def email_exist(self,email):
        try:
            with open(self.userFile,"r",encoding="utf-8") as f:
                for line in f:
                    line = line.strip()
                    line_new = line.split("#")
                    if line_new[2] == email:
                        return True
                return False
        except IOError:
            return False
        
      
    def modify(self,username):
        global user_now
        while(True):
            modify_choose = input("请输入要修改的用户信息\n n 用户名\n p 密码\n e 邮箱\n")
            if modify_choose == "n":
                while (True):
                    new_name = input("请输入新的用户名：")
                    if self.user_exist(new_name):
                        print("对不起，用户名无效或已经被使用个，请重新输入！")
                    else:
                        with open(self.userFile,"r",encoding="utf-8") as f:
                            lines = f.readlines()
                        with open(self.userFile,"w",encoding="utf-8") as f_w:
                            for line in lines:
                                line_new = line.split("#")
                                if line_new[0] == user_now[0]:
                                    temp2 = new_name + "#" + line_new[1] + "#" + line_new[2]
                                    f_w.write(temp2)
                                    print("修改成功！")
                                    user_now = temp2
                                    now_name = user_now.split("#")
                                    print("当前用户：%s" %now_name[0])
                                    continue
                                f_w.write(line)
                        return False
            elif modify_choose == "e":
                new_email = input("请输入新的邮箱地址：")
                new_email_count = new_email.count("@") 
                if new_email_count != 1:
                    print("请输入正确的邮箱")
                    continue
                else:
                    with open(self.userFile,"r",encoding="utf-8") as f:
                        lines = f.readlines()
                    with open(self.userFile,"w",encoding="utf-8") as f_w:
                        for line in lines:
                            line_new = line.split("#")
                            if line_new[0] == user_now[0]:
                                temp2 = line_new[0] + "#" + line_new[1] + "#" + new_email
                                f_w.write(temp2 + "\n")
                                user_now = temp2
                                print("修改成功！")
                                now_name = user_now.split("#")
                                print("当前用户：%s" %now_name[0])
                                continue
                            f_w.write(line)
                    return False
            elif modify_choose == "p":
                new_pwd = input("请输入新的密码：")
                with open(self.userFile,"r",encoding="utf-8") as f:
                    lines = f.readlines()
                with open(self.userFile,"w",encoding="utf-8") as f_w:
                    for line in lines:
                        line_new = line.split("#")
                        if line_new[0] == user_now[0]:
                            temp2 = line_new[0] + "#" + new_pwd + "#" + line_new[2]
                            f_w.write(temp2)
                            user_now = temp2
                            print("修改成功！")
                            now_name = user_now.split("#")
                            print("当前用户：%s" %now_name[0])
                            continue
                        f_w.write(line)
                return False
            else:
                print("请输入正确的选项：")
                continue
    def verify(self):
        print("verify")
        
    def play(self):
         
        def shanchu(province,province2,city2):
            del capitals[province[0]]
            province = random.sample(capitals.keys(),1)
            capitals[province2] = city2
            city = capitals[province[0]]
            province2 = province[0]
            city2 = city
            print(province[0])
            print("请输入该省份的省会城市：")
            answers = input('输入正确答案或者按Q或者q退出程序：')
            capitals[province2] = city2
            return answers,city,province, province2,city2


        if __name__ == '__main__':
            r = int(0)
            f = int(0)
            capitals = {'海南':'海口','湖南':'长沙','湖北':'武汉','广东':'广州','广西壮族自治区':'南宁',
                '河北':'石家庄','河南':'郑州','山东':'济南','山西':'太原','江苏':'南京',
                '浙江':'杭州','江西':'南昌','黑龙江':'哈尔滨','新疆维吾尔族自治区':'乌鲁木齐',
                '云南':'昆明','贵州':'贵阳','福建':'福州','吉林':'长春','安徽':'合肥', '四川':'成都',
                '西藏自治区':'拉萨','宁夏回族自治区':'银川','辽宁':'沈阳','青海':'西宁','甘肃':'兰州',
                '陕西':'西安', '内蒙古自治区':'呼和浩特','台湾':'台北'}
            province = random.sample(capitals.keys(),1)
            province2 = province[0]
            city = capitals[province[0]]
            city2 = city
            print(province[0])
            print("请输入该省份的省会城市：");
            answer = input('输入正确答案或者按Q或者q退出程序：')
            while(answer != 'q' and answer != 'Q'):
                if(answer == city):
                    r += 1
                    print("回答正确，继续下一小题！")
                    print()
                    answer, city, province, province2, city2 = shanchu(province,province2,city2)
                else:
                    f += 1
                    print("回答错误！正确答案是",city)
                    print()
                    print("下一小题：")
                    answer, city, province, province2, city2 = shanchu(province,province2,city2)
            if(answer == 'q' or answer == 'Q'):
                print("回答正确的数量：",r)
                print("回答错误的数量：",f)

    def main(self):
        print("欢迎来到用户管理系统")
        while(True):
            arg = input("r：注册 ，l：登录，q退出程序\n")
            if arg == "r":
                username = input("请设置用户名：")
                if self.user_exist(username):
                    print("用户名已存在，请重新设置！")
                    continue
                email = input("请输入邮箱：")
                email_count = email.count("@") 
                if email_count != 1:
                    print("请输入正确的邮箱")
                    continue
                else:
                    if self.email_exist(email):
                        print("邮箱已经被使用，请更换邮箱地址！")
                        continue
                    else:
                        pwd = input("请设置密码：")
                        pwd2 = input("请再次输入密码")
                        if pwd == pwd2:
                            if self.userRegister(username,pwd,email):
                                print("注册成功！")
                        else:
                            print("注册失败！")
                            continue
            elif arg == "l":
                username = input("请输入用户名：")
                if not self.user_exist(username):
                    print("用户名不存在，请检查！")
                    continue
                else:
                    pwd = input("请输入登录密码：")
                    if self.userLogin(username,pwd):
                        print("登录成功！")
                        print("当前用户：",username)
                        while (True):
                            choose = input("请选择要进行的操作：\np 玩游戏\nm 修改用户信息\ne 注销登陆\nq 退出程序\n")
                            if choose == "p":
                                if(user_now != []):
                                    self.play()
                                else:
                                    print("当前没有用户登录，请先登录！")
                                    break
                            elif choose == "m":
                                if(user_now != []):
                                    self.modify(username)
                                else:
                                    print("当前没有用户登录，请先登录！")
                                    break
                            elif choose == "e":
                                self.userlogout()
                            elif choose == "q":
                                sys.exit()
                                break
                            else:
                                print("请输入正确选项！")
                                continue
            elif arg == "q":
                sys.exit()
            else:
                print("输入错误，请检查！")
                continue
            
class system():
    
    
    def __init__(self):
        self.userFile = "user2.txt"
    
    
    def add(self,li):
        with open(self.userFile,"r",encoding="utf-8") as f:
            f.write(li)
    
    
    def delete(self,li):
        with open(self.userFile,"r",encoding="utf-8") as f:
            f.write(li)
    
if __name__ == '__main__':
    user_test = userLogReg()
    system_test = system()
    user_test.main()




































