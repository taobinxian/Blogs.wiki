CountDownLatch：所有线程到达预期状态后触发一个事件，以此时间通知等待线程执行后续操作。（等待线程只可以感知该事件，对触发该时间的线程是无感知的）

CyclicBarrier：所有线程在同一个屏障前等待，都到齐后一起出发执行后续的操作

以数组排序为例：

CountdownLatch实现:
     
     int count =10;
     final CountDownLatch latch = new CountDownLatch(count);
     int[] datas = new int[10240];
     int step = datas.length/count;
     for(int i=0;i<count;i++){
         int start = i*step;
         int end =(i+1)*step;
         if(i==count-1) {
            end = datas.length;
         }
         threadPool.execute(MyRunnable(latch,datas,start,end));
     }
     latch.await();
     //合并数据

  MyRunnable部分实现：

     class MyRunnable implements Runnable{
         public void run(){
             //数据排序
             latch.countDown(); 
         }
     }

CyclicBarrier实现：
     
     int count =10;
     final CyclicBarrier barrier= new CyclicBarrier(count+1);
     int[] datas = new int[10240];
     int step = datas.length/count;
     for(int i=0;i<count;i++){
         int start = i*step;
         int end =(i+1)*step;
         if(i==count-1) {
            end = datas.length;
         }
         threadPool.execute(MyRunnable2(latch,datas,start,end));
     }
     barrier.await();
     //合并数据

  MyRunnable2 run方法部分实现：

     class MyRunnable2 implements Runnable{
         public void run(){
             //数据排序
          try{
              barrier.await(); 
             }catch(InterrupptedException e){}
              catch(BrokenBarrierException e){}
         }
     }

#二者差别
CountDownLatch是在多个线程都进行了countDown以后才会触发某个事件，唤醒await在latch上的线程，而执行countDown的线程在执行完countDown之后会继续自己线程的工作

CyclicBarrier是等所有线程都到了await方法时一起返回（所有线程都会阻塞在await方法上），然后去执行各自后续操作
