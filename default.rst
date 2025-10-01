README
------

This is your ROSJect documentation!

A place to present your ROS Project to the world!

How to customize it:

-  Open your ROSJect

-  Edit the default jupyter notebook file
   (**/home/user/notebook\_ws/default.ipynb**)

-  Close or wait for it to be saved automatically

-  Your **Readme** will be updated based on your notebook

.. code:: ipython2

    print 'Hello from my ROSJect!'


.. parsed-literal::

    Hello from my ROSJect!


.. code:: ipython2

    export ROS_MASTER_URI=http://localhost:11311
    export ROS_HOSTNAME=localhost
    export ROS_IP=127.0.0.1


.. code:: ipython2

    #!/usr/bin/env python
    import rospy
    from sensor_msgs.msg import Image
    from cv_bridge import CvBridge
    import cv2
    
    def image_callback(msg):
        bridge = CvBridge()
        cv_image = bridge.imgmsg_to_cv2(msg, desired_encoding='bgr8')
        cv2.imshow("RGB Camera View", cv_image)
        cv2.waitKey(1)
    
    rospy.init_node('camera_subscriber')
    sub = rospy.Subscriber('/camera/rgb/image_raw', Image, image_callback)
    rospy.spin()


.. code:: ipython2

    if not rospy.core.is_initialized():
        rospy.init_node('object_nav', anonymous=True)


.. code:: ipython2

    #!/usr/bin/env python
    import rospy, cv2
    from sensor_msgs.msg import Image
    from cv_bridge import CvBridge
    from geometry_msgs.msg import Twist
    
    bridge = CvBridge()
    pub = rospy.Publisher('/cmd_vel', Twist, queue_size=1)
    
    def navigate(image_msg):
        cv_image = bridge.imgmsg_to_cv2(image_msg, desired_encoding='bgr8')
        hsv = cv2.cvtColor(cv_image, cv2.COLOR_BGR2HSV)
        mask = cv2.inRange(hsv, (30,150,50), (50,255,255))  # HSV range for cube
        M = cv2.moments(mask)
        twist = Twist()
        if M["m00"] > 0:
            cx = int(M["m10"]/M["m00"])
            width = cv_image.shape[1]
            if cx < width*0.4:
                twist.angular.z = 0.3
            elif cx > width*0.6:
                twist.angular.z = -0.3
            else:
                twist.linear.x = 0.2
        pub.publish(twist)
    
    # Initialize node safely
    if not rospy.core.is_initialized():
        rospy.init_node('object_nav', anonymous=True)
    
    sub = rospy.Subscriber('/camera/rgb/image_raw', Image, navigate)
    rospy.spin()


.. code:: ipython2

    # Path to your uploaded image
    img_path = "/content/e0b87789-7d59-4bd1-bc78-ec3a942021f4___RS_HL 9894.JPG"
    
    # Load and resize the image to 224x224 (MobileNetV2 input size)
    img = tf.keras.preprocessing.image.load_img(img_path, target_size=(224,224))
    
    # Convert image to array
    img_array = tf.keras.preprocessing.image.img_to_array(img)
    
    # Add batch dimension (1, 224, 224, 3)
    img_array = np.expand_dims(img_array, axis=0)
    
    # Normalize pixel values to [0, 1]
    img_array = img_array / 255.0

