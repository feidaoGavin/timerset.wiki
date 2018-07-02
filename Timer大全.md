Welcome to the timerset wiki!
> 常见timer，包含NSTimer、GCD_timer、CADisplayLink，还有不常见的CFRunLoopTimerRef、mach_absolute_time，下面依次介绍:
* NSTimer创建，基于scheduledTimerWithTimeInterval的方法构建的Timer都是不用管理Timer的RunLoop的，该构建方法，默认把构建的Timer添加到当前线程的NSDefaultRunLoopMode模式的RunLoop下
`NSTimer *timer = [NSTimer scheduledTimerWithTimeInterval:1.0 target:self selector:@selector(action:) userInfo:nil repeats:NO];`
* 对于其他形式的构建需要,需要手动添加到指定模式的RunLoop
`[[NSRunLoop currentRunLoop] addTimer:testTimer  forMode:NSRunLoopCommonModes];`
 下面是需要注意的地方：
       1. 调用创建方法后，target对象的计数器会加1，所有timer的不及时释放，会影响target对象的释放
       2. 存在延迟,如果当前线程运行时，运行任务较大，会影响当前RunLoop的循环时间，导致timer每次调用延时

* CADisplayLink,一般用于计算帧率，定时调用是60次/秒，使用与NSTimer类似，需要有指定的RunLoop驱动，使用需要注意的地方：
       1. 超过了屏幕刷新周期，就会导致跳过若干次回调调用机会
       2. 如果CPU过于繁忙，无法保证屏幕60次/秒的刷新率，就会导致跳过若干次调用回调方法的机会，跳过次数取决CPU的忙碌程度
       code e.g.:
`self.displayLink = [CADisplayLink displayLinkWithTarget:self selector:@selector(handleDisplayLink:)];    
[self.displayLink addToRunLoop:[NSRunLoop currentRunLoop] forMode:NSDefaultRunLoopMode];`

* dispatch_time的使用，首先是线程安全的，在多线程的使用中，不用去对线程访问做控制（加锁操作）
`NSTimeInterval period = 1.0; //设置时间间隔
dispatch_queue_t queue = dispatch_get_global_queue(DISPATCH_QUEUE_PRIORITY_DEFAULT, 0);
dispatch_source_t _timer = dispatch_source_create(DISPATCH_SOURCE_TYPE_TIMER, 0, 0, queue);
dispatch_source_set_timer(_timer, dispatch_walltime(NULL, 0), period * NSEC_PER_SEC, 0); //每秒执行
dispatch_source_set_event_handler(_timer, ^{
    //在这里执行事件
});
dispatch_resume(_timer);`

* CFRunLoopTimerRef的使用，线程安全：
`NSTimeInterval fireDate = CFAbsoluteTimeGetCurrent();
CFRunLoopTimerRef timer = CFRunLoopTimerCreateWithHandler(kCFAllocatorDefault, fireDate, 0.5f, 0, 0, ^(CFRunLoopTimerRef timer) {
        NSLog(@"test");
    });
CFRunLoopAddTimer(CFRunLoopGetCurrent(), timer, kCFRunLoopCommonModes);`

* mach_absolute_time，纳秒级的精确度,受影响于CPU线程之间的调度:
`uint64t start = 0; 
uint64t end = 0; 
uint64_t elapsed = 0;
mach_timebase_info_t timeBaseInfo = mach_timebase_info(info);
start = mach_absolute_time();
end = mach_absolute_time();
elapsed = end - start;
uint64_t elapsedNanoSeconds = elapsed * sTimebaseInfo.numer / sTimebaseInfo.denom;`
### 使用注意：
  定时器，对象A持有定时器，定时器target持有对象，这种情况下，会导致循环引用，可以采用weak对象，或者在其他地方做释放，或者直接block调用，不用持有target