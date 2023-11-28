### ChatHistory 数据结构

用户的聊天历史记录，记录以对象数组的方式保存在localStorage中，它的键名是`chatHistory_${username}`，其中`username`是用户的用户名。每个记录对象包含这些属性：
，每个记录对象包含这些属性：

- `id`：字符串，唯一的聊天ID。
- `title`：字符串，聊天的标题。
- `profileName`：字符串，该聊天使用的AI profile的名称。
- `createdAt`：字符串，该聊天创建的时间，ISO时间字符串格式。
- `updatedAt`：字符串，该聊天最后更新的时间，ISO时间字符串格式。

`ChatHistoryManager` 这个类是用于管理在localStorage中存储的聊天历史的，其基本的数据结构可以表示如下：


`ChatHistory`的`id`和`Message`的键名（用于在localStorage中存储消息的键名）之间存在对应关系。`ChatHistory`的`id`被定义为用户的用户名和聊天使用的AI profile的名称，还有一个生成的UUID。

这里的命名规范是`username_profileName_uuid`，其中：

- `username`是用户名，
- `profileName`是聊天使用的AI profile的名称，
- `uuid`是一个调用`uuidv4`函数生成的唯一标识符 (UUID)。 

这种存储结构和命名规范允许应用为每个用户的每个聊天会话保存唯一的消息记录，尽管应考虑确保userName和profileName中不含有`_`字符，以避免混淆和分析错误。

### Message 数据结构

这些消息以对象数组的方式存储在localStorage中，每个消息对象包含这些属性：

- `role`：字符串，指示发送消息的一方，可能是 "user" 或 "assistant"。
- `content`：字符串，消息的内容。
- `messageId`：字符串，唯一标识每条消息的ID。通过 Math.random().toString(36).slice(2, 10) 生成。
- `isActive`：布尔值，指示消息是否处于活动状态。
- `createdAt`：字符串，该聊天创建的时间，ISO时间字符串格式。

LocalStorage中存储的数据如下：
测试数据可以使用以下数据：
{
  "demo_EnglishTeacher_b20a1d99-c08b-42b3-8349-d5a24ddb0f8a": "[{\"role\":\"user\",\"content\":\"Cross和Across的区别\",\"messageId\":\"b7p59b0s\",\"isActive\":true}]",
  "guest_AI": "[{\"role\":\"user\",\"content\":\"hi\",\"messageId\":\"yx4ae4eu\",\"isActive\":false},{\"role\":\"assistant\",\"content\":\"Hello! How can I assist you today?\",\"messageId\":\"pfqop48p\",\"isActive\":false}]",
 "chatHistory_guest": "[{\"id\":\"guest_AI\",\"title\":\"对话开始\",\"profileName\":\"AI\",\"createdAt\":\"2023-10-24T16:18:15.633Z\",\"updatedAt\":\"2023-11-18T08:36:26.204Z\"},{\"id\":\"guest_Writer\",\"title\":\"对话开场\",\"profileName\":\"Writer\",\"createdAt\":\"2023-10-24T16:18:18.238Z\",\"updatedAt\":\"2023-10-27T01:45:35.638Z\"},{\"id\":\"guest_Designer\",\"title\":\"增强chat-history-container的层次感\",\"profileName\":\"Designer\",\"createdAt\":\"2023-10-24T16:18:17.099Z\",\"updatedAt\":\"2023-10-24T16:18:17.100Z\"}]",
...
}

现在，受到LocalStorage的存储限制，我需要把聊天记录和索引存储到Azure Storage的表中。

以下是数据模型设计的一个示例：

**ChatHistories Table:**

| PartitionKey | RowKey | title | createdAt | updatedAt | profileName | id |
| ------------ | ------ | ----- | --------- | --------- | ------- | -- |
| username     | uuid   | title | timestamp | timestamp | profileName | (chatId)username_profileName_uuid |


**Messages Table:**

| PartitionKey | RowKey | role | content | isActive | Timestamp |
| ------------ | ------ | -------- | ---- | ------- | --------- |
| chatId(username_profileName_uuid) | messageId | user or assistant | message | true or false |

这样，我们可以按照timestamp来排序聊天历史记录，从而实现按照时间顺序来展示聊天历史记录。

我们的页面加载逻辑是这样的：
1. 用户登录后，从LocalStorage中加载这个用户的聊天历史记录列表
2. 从LocalStorage中读取用户当前的聊天profile，加载这个profile中最近的一个聊天历史记录中的消息
3. 切换聊天历史记录时，通过LocalStorage中的聊天历史记录ID，加载聊天历史记录中的消息
4. 当用户与聊天机器人交互时，将消息保存到LocalStorage中对应的聊天历史记录中，这些交互包括：用户发送消息，用户删除消息，用户重试消息，用户切换聊天历史记录，用户切换聊天profile等

我们需要在这些交互中，将聊天历史记录和消息同步到Azure Table Storage中，以确保数据的一致性。

##同步方案

以下是整理和汇总的同步方案文档，包括了所有的同步逻辑和操作细节：

### 用户交互和同步逻辑

1. **用户登录后**
   - 从LocalStorage加载用户的聊天历史记录列表。
   - 对于每个加载的聊天历史记录，执行同步检查。

2. **加载聊天历史记录**
   - 从LocalStorage读取用户当前的聊天profile。
   - 加载profile中最近的聊天历史记录的消息。
   - 执行同步检查以确保聊天历史记录是最新的。

3. **切换聊天历史记录**
   - 根据LocalStorage中的ID加载选定聊天历史记录的消息。
   - 执行同步检查，确定是否需要下载服务器的更新。

4. **用户发送消息**
   - 消息发送到服务器并确认同步后，记录消息服务器端`timestamp`。
   - 否则，放入重试队列，并持续尝试直到成功。

5. **用户删除消息**
   - 在LocalStorage中物理删除消息。
   - 添加删除操作到同步队列以在服务器上执行逻辑删除。

6. **用户切换消息状态为inactive**
   - 更新LocalStorage中的状态。
   - 添加状态更新到同步队列。

7. **用户新建聊天历史记录**
   - 保存到LocalStorage并标记为新创建（无`timestamp`）。
   - 添加创建操作到同步队列。

8. **用户删除聊天历史记录**
   - 在LocalStorage中物理删除记录。
   - 添加删除操作到同步队列。

9. **用户更新聊天历史记录**
   - 更新LocalStorage中的`updatedAt`字段和标题（如有更改）。
   - 添加记录更新操作到同步队列。

10. **周期性同步**
    - 定期与服务器同步，拉取更新和推送更改。
    - 处理服务器上逻辑删除的记录，进行相应的LocalStorage物理删除。

### 同步检查与队列操作细节

- **同步检查逻辑：**
  - 新记录（字段中无`timestamp`）：直接添加到同步队列以进行上传。
  - 存在的记录：对比LocalStorage中的`timestamp`字段和服务器端的`timestamp`字段，确定同步方向。
    - 如果本地更新，则上传至服务器。
    - 如果服务器更新，则从服务器下载新数据。

- **同步队列：**
  - 使用Web Worker进行后台同步处理，以避免阻塞UI线程。
  - 所有用户操作导致的增加、更新、删除都添加到队列中。
  - Web Worker处理队列，按顺序执行同步任务，失败则重新排队。
  - 成功操作后，更新LocalStorage中的`timestamp`。

- **异步和重试机制：**
  - 未能成功同步的操作重新排入队列末尾，设置最大重试次数以防无限循环。
  - 提供反馈机制以通知用户同步的状态和结果。

### 注意事项

- 确保处理好LocalStorage的容量限制和性能影响。
- 适当计划同步重试逻辑，以免过度负载服务器或造成不必要的网络流量。
- 测试同步流程，在多种网络和并发编辑场景下验证同步的准确性和健壮性。
- 我们将使用Web Worker来处理同步队列，以避免阻塞UI线程。
- 最重要的是，确保用户可以很好的理解同步状态和其对应用行为的影响。安排一种机制来清晰地显示当前同步状态，比如通过小图标或者状态消息。


除了上述内容外，我们还要考虑，应周期性检查localStorage的使用率，按照历史记录中createAt()/updateAt()字段，从历史记录中及时删除久该历史记录中的消息记录，以避免localStorage的使用率过高。

为了实现这个同步方案，我们定义了一个同步管理模块`/public/components/SyncManager` 的模块，会包含了以下的功能：

- 管理同步队列
- 执行同步任务
- 处理同步失败的重试逻辑
- 持久化同步状态

我们定义了一个Web Worker `/public/workers/syncWorker.js`来执行同步任务，以避免阻塞UI线程。
队列存储那些需要与云端同步的项；Worker用来在后台执行同步操作。我们使用Web Worker而非普通JavaScript调用，是因为该操作可能会很耗时。处理同步逻辑时，任何失败的同步项都会重新入队，但会附加一个重试次数。一旦该项失败的次数超过设定的最大重试次数，我们可以选择通知用户或记录日志。这个类需要与`StorageManager` 通信以处理LocalStorage相关操作，和API接口通信以处理实际的同步。

接下来，已经实现了
1. **用户登录后**
   - 从LocalStorage加载用户的聊天历史记录列表。
   - 对于每个加载的聊天历史记录，执行同步检查。

2. **加载聊天历史记录**
   - 从LocalStorage读取用户当前的聊天profile。
   - 加载profile中最近的聊天历史记录的消息。
   - 执行同步检查以确保聊天历史记录是最新的。

- **同步检查逻辑：**
  - 新记录（字段中无`timestamp`）：直接添加到同步队列以进行上传。
  - 存在的记录：对比LocalStorage中`localHistory.timestamp`和服务器端`localHistory.timestamp`字段，确定同步方向。
    - 如果本地更新，则上传至服务器，同时更新LocalStorage中的`timestamp`字段。
    - 如果服务器更新，则从服务器下载新数据。
    - `timestamp`字段是一个时间戳，用于标识记录的最后更新时间，它是在服务器端生成的，所以没有同步的话，本地的`timestamp`字段是不存在的。
    - 如果cloudHistory.isDeleted为true，则需要在LocalStorage中删除对应的聊天历史记录，并且需要删除本地对应的消息记录