<%* 
 /* 智能区分版：只针对有 Folder Note 的文件夹执行双击折叠 */ 
 setTimeout(() => { 
     if (window.hasObsidianFolderSmartToggle) return; 
 
     window.addEventListener('dblclick', (event) => { 
         // 1. 获取点击的行 
         const folderTitle = event.target.closest('.nav-folder-title'); 
         if (!folderTitle) return; 
 
         // 2. 【核心判断】：只有包含 'has-folder-note' 类名的文件夹才运行脚本 
         // 如果是普通文件夹，直接返回，让 Obsidian 原生双击逻辑接管 
         if (!folderTitle.classList.contains('has-folder-note')) { 
             console.log("普通文件夹，交给系统原生处理"); 
             return; 
         } 
 
         const path = folderTitle.getAttribute('data-path'); 
         if (!path) return; 
 
         // 3. 执行强制折叠逻辑 
         const fileExplorerLeaf = app.workspace.getLeavesOfType('file-explorer')[0]; 
         if (fileExplorerLeaf) { 
             const view = fileExplorerLeaf.view; 
             const fileItem = view.fileItems ? view.fileItems[path] : null; 
 
             if (fileItem) { 
                 console.log(`检测到 FolderNote 文件夹，强制切换状态: ${path}`); 
                 fileItem.setCollapsed(!fileItem.collapsed); 
                 
                 // 4. 彻底杀掉事件，防止它去触发插件打开笔记 
                 event.preventDefault(); 
                 event.stopPropagation(); 
             } 
         } 
     }, true); // 注意这里的 true，表示在“捕获阶段”拦截，优先级最高 
 
     window.hasObsidianFolderSmartToggle = true; 
     console.log("【智能区分版】双击折叠脚本已就绪"); 
 }, 2000); 
 %> 
