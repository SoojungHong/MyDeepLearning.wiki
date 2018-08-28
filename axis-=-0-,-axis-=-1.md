# How axis = 0 and axis =1 are different? 

(For example following code)
 
x = tf.constant([[1., 1.], [2., 2.]])

tf.reduce_mean(x)  # 1.5

tf.reduce_mean(x, 0)  # [1.5, 1.5]

tf.reduce_mean(x, 1)  # [1.,  2.]

# If axis = 0
computation run vertically downward across rows 

# If axis = 1
computation run horizontally across columns 