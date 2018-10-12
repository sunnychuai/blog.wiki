业务需求：
- 拖拽或点击选择文件后立即自动上传
- 多文件上传（合并为1个请求）
- 上传时显示文件列表和上传进度
- 上传过程中，可以取消上传

*element-ui的 upload组件 选择多个文件上传时是一个一个的上传，即都是单独的http请求，目前api中不支持多文件合并一个http请求上传，所以自己动手实现了一个*

### DragEvent 拖拽事件

- dragstart：用户开始拖动元素或选择文本时触发此事件
- drag：正在拖动元素或选择文本时触发此事件
- dragend：当拖动操作结束时（释放鼠标按钮或按下退出键）触发
- dragenter：当拖动的元素或选取的文件进入放置目标
- dragover：拖来拖去
- dragleave：拖动的元素或选取的文件移出放置目标
- drop：当在有效放置目标上，放置元素或选择文本时触发此事件

通过drop事件的 `e.dataTransfer.files` 获取上传的文件对象

```javascript
Object.prototype.toString.call(e.dataTransfer.files) //"[object FileList]"

// 正确的遍历文件对象的方式
const files = e.dataTransfer.files
for (let i = 0; i < files.length; i++) {
    console.log(files[i].name)
}
```

### 不支持文件夹上传

FileReader是html5 提供的读取文件的api

- readAsBinaryString：二进制读取
- readAsDataURL：读取base64
- readAsText：（指定编码）文本读取

```javascript
// 示例
var fr = new FileReader();
fr.readAsBinaryString(file);
//fr.readAsDataURL(file);
//fr.readAsText(file);
fr.onload = function(e){
   var data = this.result;
}
fr.onerror = function(e){
    //...
}
```

但是读取文件夹的时候会触发error，因此可以用这个特点去判断上传的文件是否是文件夹

```javascript
function myFileReader(file, callback){
    if(!window.FileReader){
        callback(true,file);
        return false;
    }
    var fr = new FileReader();
    fr.readAsDataURL(file);
    fr.onload = function(e){
        callback(true,file);
    }
    fr.onerror = function(e){
        callback(false, file);  
    }
    return true;
};
myFileReader(file,function(result,file){
    if(result){
        //文件
    }else{
        //文件夹
    }
});
```
### XMLHttpRequest 对象
[XMLHttpRequest 对象](https://github.com/sunnychuai/blog/wiki/XMLHttpRequest%E7%9A%84%E7%9B%B8%E5%85%B3%E5%B1%9E%E6%80%A7%E3%80%81%E6%96%B9%E6%B3%95%E5%8F%8A%E4%BA%8B%E4%BB%B6)

### ProgressEvent 进度事件

onprogress 事件的回调函数接收一个 event 对象，包含以下属性：

- target：指向XHR对象实例，因而可以访问到XHR对象的所有方法和属性
- lengthComputable：进度信息是否可用的布尔值
- loaded：表示底层进程已经执行的工作量，即已经接收的字节数
- total：底层进程正在执行的工作总量

### 完整的代码：

```vue
<template>
    <div class="upload" :class="{ light: isLight }">
      <el-button size="small" type="danger" @click="cancelUpload" class="cancel-upload-btn">取消上传</el-button>
      <div class="upload-file">
        <div class="upload-dragger"
          :class="{ 'is-dragover': isDragOver }"
          @click="handleUploadClick"
          @dragenter.prevent="handleDragEnter"
          @dragover.prevent="handleDragOver"
          @dragleave.prevent="handleDragLeave"
          @drop.prevent="handleDrop">
          <i class="el-icon-upload"></i>
          <div class="upload-text">将文件拖到此处，或<em>点击上传</em></div>
        </div>
        <input type="file" name="file" ref="uploadFile" multiple="multiple" class="upload-input" @change="handleUploadChange">
        <ul class="upload-list">
          <li v-for="(item, index) in fileList" :key="index" class="upload-list-item">
            <a class="upload-list-item-name"><i class="el-icon-document"></i> {{item.name}}</a>
          </li>
        </ul>
      </div>
      <div class="upload-progress" v-show="showProgress">
        <el-progress type="circle" :percentage="uploadPercent"></el-progress>
      </div>
    </div>
</template>
```

```vue
<script>
export default {
    name: 'upload-file',
    data () {
      return {
        fileList: [],
        formData: '',
        uploadPercent: 0,
        showProgress: false,
        xhr: null,
        isLight: false,
        isDragOver: false
      }
    },
    methods: {
      handleUploadClick() {
        this.$refs.uploadFile.click()
      },
      handleUploadChange(e) {
        this.fileList = e.target.files
        this.handleSubmitUpload()
      },
      handleDragEnter() {
        this.isLight = true
      },
      handleDragOver() {
        this.isLight = true
        this.isDragOver = true
      },
      handleDragLeave() {
        this.isLight = false
        this.isDragOver = false
      },
      handleDrop(e) {
        this.isDragOver = false
        this.fileList = e.dataTransfer.files
        this.handleSubmitUpload()
      },
      handleSubmitUpload() {
        if (this.showProgress) {
          return false
        }
        if (this.fileList.length === 0) {
          return this.$notify.warning({
            title: '警告',
            message: '请选择上传的文件',
            duration: 2000
          });
        }
        this.isLight = true
        this.formData = new FormData()
        for(let i = 0; i < this.fileList.length; i++){
          this.formData.append(`file${i}`, this.fileList[i])
        }
        this.xhr = new XMLHttpRequest()
        this.xhr.open("post", '/api/v1/device/upload2Device/', true)
        this.xhr.upload.addEventListener("progress", this.uploadProgress, false)
        this.xhr.addEventListener("load", this.uploadComplete, false)
        this.xhr.addEventListener("error", this.uploadFailed, false)
        this.xhr.addEventListener("abort", this.uploadCanceled, false)
        this.xhr.send(this.formData)
      },
      cancelUpload() {
        if (this.showProgress) {
          this.xhr.abort()
        }
      },
      uploadProgress(event) {
        if (event.lengthComputable) {
          this.showProgress = true
          this.uploadPercent = Math.round(event.loaded * 100 / event.total)
          if (this.uploadPercent > 0 && this.uploadPercent < 100) {
            this.isLight = true
          }
        } else {
          this.$notify.warning({
            title: '警告',
            message: '无法计算上传进度',
            duration: 2000
          });
        }
      },
      uploadComplete(e) {
        const { status, readyState} = this.xhr
        if (status === 413) {
          this.$notify.error({
            title: '错误',
            message: '上传文件太大',
            duration: 2000
          })
          this.clearUploadFiles()
          return false
        }
        if (status !== 200 || readyState !== 4) {
          this.$notify.error({
            title: '错误',
            message: status,
            duration: 2000
          })
          this.clearUploadFiles()
          return false
        }
        const { code, data, message } = JSON.parse(e.currentTarget.response)
        switch (code) {
          case 401:
            location.href = `${data}?redirectUrl=${encodeURIComponent(location.href)}`
            break
          case -2:
            this.$notify.error({
              title: '权限错误',
              message: message,
              duration: 2000
            });
            break
          case 0:
            this.$notify.success({
              title: '成功',
              message: '上传成功',
              duration: 2000
            })
            break
        }
        this.clearUploadFiles()
      },
      uploadFailed() {
        this.$notify.error({
          title: '错误',
          message: '上传失败',
          duration: 2000
        });
        this.clearUploadFiles()
      },
      uploadCanceled() {
        this.$notify.warning({
          title: '警告',
          message: '上传被取消',
          duration: 2000
        });
        this.clearUploadFiles()
      },
      clearUploadFiles() {
        this.fileList = []
        this.$refs.uploadFile.value = ''
        this.uploadPercent = 0
        this.showProgress = false
        this.isLight = false
        this.xhr = null
      },
    },
  }
</script>
```