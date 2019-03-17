#!/usr/bin/env python
# _*_coding:utf-8_*_

import os
import shutil


class FileHandler(object):
    @staticmethod
    def get_file_list_by_fix_time(folder_path):
        file_list = os.listdir(folder_path)
        if not file_list:
            return
        else:
            # 注意，这里使用lambda表达式，将文件按照最后修改时间顺序升序排列
            # os.path.getmtime() 函数是获取文件最后修改时间
            # os.path.getctime() 函数是获取文件最后创建时间
            file_list = sorted(file_list, key=lambda x: os.path.getctime(os.path.join(folder_path, x)))
            return file_list

    @staticmethod
    def move_file(file_list, original_folder_path, new_folder_path):
        for file in file_list:
            original_file_path = os.path.join(original_folder_path, file)
            new_file_path = os.path.join(new_folder_path, file)
            shutil.move(original_file_path, new_file_path)


if __name__ == '__main__':
    original_folder_path = 'C:\\Users\\lenovo\\Desktop\\yuwenyue'
    new_folder_path = 'C:\\Users\\lenovo\\Desktop\\zhanghe'
    file_list = FileHandler.get_file_list_by_fix_time(original_folder_path)
    print(file_list)
    FileHandler.move_file(file_list, original_folder_path, new_folder_path)
