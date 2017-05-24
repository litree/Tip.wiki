```
import net.contentobjects.jnotify.JNotify;
import net.contentobjects.jnotify.JNotifyListener;

public void produce(String path, boolean watchSubtree) throws JNotifyException {
        logger.info("starting producing loop...");
        int mask = JNotify.FILE_CREATED | JNotify.FILE_DELETED | JNotify.FILE_MODIFIED | JNotify.FILE_RENAMED;
        int watchID = JNotify.addWatch(path, mask, watchSubtree, new JNotifyListener() {
            public void fileRenamed(int wd, String rootPath, String oldName, String newName) {
                
            }

            public void fileModified(int wd, String rootPath, String name) {
                 // logger.info("JNotifyTest.fileModified() : wd #" + wd + " root = " + rootPath + ", " + name);
            }

            public void fileDeleted(int wd, String rootPath, String name) {
                 // logger.info("JNotifyTest.fileDeleted() : wd #" + wd + " root = " + rootPath + ", " + name);
            }

            public void fileCreated(int wd, String rootPath, String name) {
                 // logger.info("JNotifyTest.fileCreated() : wd #" + wd + " root = " + rootPath + ", " + name);
            }
        });

        while (true) {
            try {
                Thread.sleep(1000);
            }
            catch (InterruptedException ie) {
                Thread.interrupted();
            }
        }

    }
```

maven使用
```
<dependency>
            <groupId>net.contentobjects.jnotify</groupId>
            <artifactId>jnotify</artifactId>
            <version>0.94</version>
        </dependency>
```