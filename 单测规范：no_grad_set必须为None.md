# 本规范说明
  如果在跑单测的时候 发现有个变量的反向出错了，但他把这个变量加到no_grad_set里面，则单测就不会做检查，也就不会发现此错误。
  故为了防止规范no_grad_set值的使用，提出了no_grad_set值必须为None的规范，在OpTest中添加了相应检测方法，在CI中添加了对本规范白名单的检查
# 本规范检查内容
  OP单测中需要满足条件：单测的测试用例中的no_grad_set必须为None
# CI检查方法
  * 背景：对于待修复的OP，加入本规范的待修复白名单，跳过检查。白名单路径： 
     [https://github.com/Ppython/paddle/fluid/tests/unittests/white_list/no_grad_set_white_list.py](https://github.com/PaddlePaddle/Paddle/blob/develop/python/paddle/fluid/tests/unittests/white_list/no_grad_set_white_list.py)
  * CI中增加对白名单的检查，如果需要修改，请联系特定人员审核。
# 未通过检查的修改建议
  * 请将no_grad_set设置为None
  * 必须设置no_grad_set值，请联系特定人员审核。如果同意，可以该单测放入NO_CHECK_LIST中，跳过no_grad_set检查
  若遇到其他问题，请联系@[chenjiao](chenjiaobuaa@126.com)
