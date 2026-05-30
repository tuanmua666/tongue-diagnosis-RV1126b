# 定义我们使用的交叉编译器
CC = aarch64-none-linux-gnu-gcc

# 编译指令：告诉 make 怎么把 hello.c 变成 hello_zhao
hello_zhao: hello.c
	$(CC) hello.c -o hello_zhao

# 清理指令：用来删掉编译出来生成的程序
clean:
	rm -f hello_zhao

# 一键起飞指令：编译并直接传到板子里
push: hello_zhao
	scp -O hello_zhao root@192.168.133.20:/userdata/