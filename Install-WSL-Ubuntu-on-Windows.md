# Windows Power Shell Admin mode
`wsl --install -d Ubuntu` Install Ubuntu\
Set up username and password\
# In the Ubuntu Prepartion
Install necessary tool, use code below:\
`sudo apt update`\
`sudo apt install g++ gdb make ninja-build rsync zip`\
`sudo apt install -y openssh-server build-essential gdb rsync make zip`\
Download and import necessary file from https://github.com/Microsoft/CMake/releases\
Choose the x64 version\
Set it executable:\
`chmod +x cmake-3.11.18033000-MSVC_2-Linux-x86_64.sh`
`sudo ./cmake-3.11.18033000-MSVC_2-Linux-x86_64.sh --skip-license --prefix=/usr`


https://learn.microsoft.com/zh-cn/windows/wsl/install\
https://learn.microsoft.com/zh-cn/cpp/build/walkthrough-build-debug-wsl2?view=msvc-170\

