### Block 的 WeakSelf 与 StrongSelf
weakSelf 是为了block不持有self，避免Retain Circle循环引用。
在 Block 内如果需要访问 self 的方法、变量，建议使用 weakSelf。
strongSelf的目的是因为一旦进入block执行，假设不允许self在这个执行过程中释放，就需要加入strongSelf。block执行完后这个strongSelf 会自动释放，没有不会存在循环引用问题。
如果在 Block 内需要多次 访问 self，则需要使用 strongSelf。