import sys

from PyQt5 import QtCore, QtGui, QtWidgets, Qt
from PyQt5.QtGui import QIcon
from PyQt5.QtWidgets import *
from PyQt5.QtCore import *


class Ui_MainWindow(QtWidgets.QMainWindow):

    def __init__(self):
        super(Ui_MainWindow,self).__init__()
        self.setupUi(self)
        self.retranslateUi(self)
        self.inputPath = ""
        self.outputPath = ""

    def setupUi(self, MainWindow):
        MainWindow.setObjectName("MainWindow")
        MainWindow.resize(430, 250)
        
        self.centralWidget = QtWidgets.QWidget(MainWindow)
        self.centralWidget.setObjectName("centralWidget")
        
        self.inputPathlineEdit = QtWidgets.QLineEdit(self.centralWidget)
        self.inputPathlineEdit.setGeometry(QtCore.QRect(105, 28, 230, 20))
        self.inputPathlineEdit.setText("")
        self.inputPathlineEdit.setObjectName("inputPathlineEdit")
        
        self.outputPathlineEdit = QtWidgets.QLineEdit(self.centralWidget)
        self.outputPathlineEdit.setGeometry(QtCore.QRect(105, 68, 230, 20))
        self.outputPathlineEdit.setText("")
        self.outputPathlineEdit.setObjectName("outputPathlineEdit")
        
        self.inputPathlabel = QtWidgets.QLabel(self.centralWidget)
        self.inputPathlabel.setGeometry(QtCore.QRect(30, 30, 60, 12))
        self.inputPathlabel.setTextFormat(QtCore.Qt.AutoText)
        self.inputPathlabel.setObjectName("inputPathlabel")
        
        self.outputPathlabel = QtWidgets.QLabel(self.centralWidget)
        self.outputPathlabel.setGeometry(QtCore.QRect(30, 70, 60, 12))
        self.outputPathlabel.setObjectName("outputPathlabel")

        self.inputPathButton = QtWidgets.QPushButton(self.centralWidget)
        self.inputPathButton.setGeometry(QtCore.QRect(345, 28, 35, 20))
        self.inputPathButton.setObjectName("pushButton")
        self.inputPathButton.clicked.connect(self.changeInputPath)

        self.outputPathButton = QtWidgets.QPushButton(self.centralWidget)
        self.outputPathButton.setGeometry(QtCore.QRect(345, 68, 35, 20))
        self.outputPathButton.setObjectName("pushButton")
        self.outputPathButton.clicked.connect(self.changeOutputPath)
        
        self.pushButton = QtWidgets.QPushButton(self.centralWidget)
        self.pushButton.setGeometry(QtCore.QRect(310, 200, 90, 30))
        self.pushButton.setObjectName("pushButton")
        self.pushButton.clicked.connect(self.convert)

        self.progressBar = QtWidgets.QProgressBar(self.centralWidget)
        self.progressBar.setGeometry(QtCore.QRect(105, 120, 260, 20))
        self.progressBar.setProperty("value", 0)
        self.progressBar.setObjectName("progressBar")
        
        MainWindow.setCentralWidget(self.centralWidget)

        self.retranslateUi(MainWindow)
        QtCore.QMetaObject.connectSlotsByName(MainWindow)

    def retranslateUi(self, MainWindow):
        _translate = QtCore.QCoreApplication.translate
        MainWindow.setWindowTitle(_translate("MainWindow", "TFRecord转换器"))
        self.inputPathlabel.setText(_translate("MainWindow", "输入路径："))
        self.outputPathlabel.setText(_translate("MainWindow", "输出路径："))
        self.inputPathButton.setText(_translate("MainWindow", "..."))
        self.outputPathButton.setText(_translate("MainWindow", "..."))
        self.pushButton.setText(_translate("MainWindow", "转换"))

    def convert(self):
        self.inputPath = self.inputPathlineEdit.text()
        self.outputPath = self.outputPathlineEdit.text()
        print("self.inputPath" + self.inputPath)
        print("self.outputPath" + self.outputPath)

        """if login_user == 'admin' and login_password == '123456':
            MainWindow.close()
        else:
            QMessageBox.warning(self,
                    "警告",
                    "用户名或密码错误！",
                    QMessageBox.Yes)
            self.inputPathlineEdit.setFocus()"""

    def changeInputPath(self):
        __appname__ = "hello"
        path = ""
        self.inputPath = QFileDialog.getExistingDirectory(self,
                                                       '%s - Save annotations to the directory' % __appname__, path,  QFileDialog.ShowDirsOnly
                                                       | QFileDialog.DontResolveSymlinks)
        self.inputPathlineEdit.setText(self.inputPath)

    def changeOutputPath(self):
        __appname__ = "hello"
        path = ""
        self.outputPath = QFileDialog.getExistingDirectory(self,
                                                       '%s - Save annotations to the directory' % __appname__, path,  QFileDialog.ShowDirsOnly
                                                       | QFileDialog.DontResolveSymlinks)
        self.outputPathlineEdit.setText(self.inputPath)
            
if __name__ == "__main__":
    app = QtWidgets.QApplication(sys.argv)
    MainWindow = QtWidgets.QMainWindow()
    ui = Ui_MainWindow()
    ui.setupUi(MainWindow)
    MainWindow.show()
    sys.exit(app.exec_())
