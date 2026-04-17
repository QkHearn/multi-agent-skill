# 应用浮窗开发指导

**更新时间:** 2026-04-16

## 场景介绍

应用浮窗是悬浮在其他应用界面上的小型窗口，为应用提供灵活的窗口管理能力。应用可以在小窗口中展示内容或提供快捷操作，用户可以在进行其他界面操作的同时查看应用浮窗内容，提升使用体验。

应用浮窗可与闪控球联合使用，实现一致的窗口生命周期和用户点击触发的互相切换。

> **说明**
> 
> 从API version 26开始，支持使用应用浮窗能力。
> 
> 本模块仅支持Stage模型。

## 约束与限制

- 基于安全考虑，仅允许应用在前台时启动应用浮窗，并且需要具有`ohos.permission.FLOAT_VIEW`权限。
- 同一个应用只能启动一个应用浮窗。在启动多个应用浮窗时，会返回错误码1300033。
- 应用已启动闪控球或画中画窗口时，无法启动应用浮窗，需先停止其他悬浮窗口。
- 仅支持Stage模型。

## 接口说明

以下是应用浮窗功能的常用接口，更多接口及使用参考`@ohos.window.floatView (应用浮窗)`。

| 接口名 | 描述 |
|--------|------|
| `isFloatViewEnabled(): boolean` | 判断当前设备是否支持应用浮窗功能。 |
| `create(config: FloatViewConfiguration): Promise<FloatViewController>` | 创建应用浮窗控制器。 |
| `bind(floatViewController: FloatViewController, floatingBallController: FloatingBallController, floatingBallParams: FloatingBallParams): Promise<void>` | 绑定应用浮窗和闪控球。 |
| `unbind(floatViewController: FloatViewController, floatingBallController: FloatingBallController): Promise<void>` | 解绑应用浮窗和闪控球。 |
| `getFloatViewLimits(): FloatViewLimits` | 获取应用浮窗窗口的限制。 |

**FloatViewController常用接口：**

| 接口名 | 描述 |
|--------|------|
| `setUIContext(path: string, storage?: LocalStorage): Promise<void>` | 设置应用浮窗的UI内容。 |
| `setWindowSize(size: Size): Promise<void>` | 设置应用浮窗窗口大小。 |
| `start(): Promise<void>` | 启动应用浮窗窗口。 |
| `stop(): Promise<void>` | 停止应用浮窗窗口。 |
| `setFloatViewVisibilityInApp(isVisible: boolean): Promise<void>` | 设置应用在前台时应用浮窗窗口是否可见。 |
| `restoreMainWindow(wantParameters?: Record<string, Object>): Promise<void>` | 恢复应用浮窗的主窗口到前台。 |
| `getWindowProperties(): FloatViewProperties` | 获取应用浮窗窗口的属性。 |
| `onStateChange(callback: Callback<FloatViewStateChangeInfo>): void` | 注册应用浮窗状态变化的监听事件。 |
| `offStateChange(callback?: Callback<FloatViewStateChangeInfo>): void` | 取消应用浮窗状态变化的监听事件。 |
| `onRectChange(callback: Callback<FloatViewRectChangeInfo>): void` | 注册应用浮窗矩形区域变化的监听事件。 |
| `offRectChange(callback?: Callback<FloatViewRectChangeInfo>): void` | 取消应用浮窗矩形区域变化的监听事件。 |
| `onLimitsChange(callback: Callback<FloatViewLimits>): void` | 注册应用浮窗限制变化的监听事件。 |
| `offLimitsChange(callback?: Callback<FloatViewLimits>): void` | 取消应用浮窗限制变化的监听事件。 |

## 交互方式

应用浮窗提供以下交互方式：

- **拖动窗口**：可以手动拖拽应用浮窗改变位置，拖拽时自动避让状态栏、导航条等系统组件 `[?]`<sup>[推断-1]</sup>。
- **调整尺寸**：可以拖动窗口边缘调整窗口大小，实际尺寸需满足`getFloatViewLimits()`返回的限制范围 `[API]`。
- **标题栏操作**：点击标题栏关闭按钮可关闭应用浮窗，停止原因为"TITLE_BAR_CLICK_STOP" `[CODE]`。
- **垃圾桶删除**：拖拽窗口到垃圾桶区域（底部中部区域）松手即可删除 `[?]`<sup>[推断-2]</sup>，停止原因为"DUMPSTER_STOP" `[CODE]`。
- **侧边栏功能**：应用浮窗可进入系统侧边栏暂存，状态变为IN_SIDEBAR `[CODE]`。
- **与闪控球切换**：绑定状态下，用户点击可触发应用浮窗与闪控球互相切换 `[API]`。
- **恢复主窗口**：在应用浮窗页面中调用`restoreMainWindow()`可恢复应用主窗口到前台 `[API]`。

## 应用浮窗规格

应用浮窗的窗口尺寸限制通过`getFloatViewLimits()`接口获取，返回`FloatViewLimits`对象包含：

| 属性 | 类型 | 说明 |
|------|------|------|
| minSize | Size | 应用浮窗的最小尺寸（宽度、高度）。 |
| maxSize | Size | 应用浮窗的最大尺寸（宽度、高度）。 |
| ratioLimits | Array<RatioLimit> | 应用浮窗的宽高比限制列表。 |

建议在设置窗口大小前先调用`getFloatViewLimits()`获取推荐范围，并通过`onLimitsChange()`监听限制变化。

应用浮窗窗口属性通过`getWindowProperties()`获取，返回`FloatViewProperties`对象：

| 属性 | 类型 | 说明 |
|------|------|------|
| windowId | number | 应用浮窗窗口ID。 |
| displayId | number | 应用浮窗显示ID。 |
| windowRect | Rect | 应用浮窗窗口矩形区域。 |
| windowScale | number | 应用浮窗窗口缩放比例。 |
| titleBarRect | Rect | 应用浮窗标题栏矩形区域。 |
| inSidebar | boolean | 应用浮窗是否在侧边栏中。 |

## 模板类型

目前支持圆角矩形模板类型`FloatViewTemplateType.ROUNDED_RECTANGLE`。

**图1 圆角矩形应用浮窗示意图**

![圆角矩形应用浮窗示意图](./images/placeholder-fv-1.png)

## 与闪控球联合使用

应用浮窗可与闪控球绑定使用，实现以下能力：

- 绑定成功后，调用任一控制器的启动接口均会同时创建应用浮窗窗口和闪控球窗口，同一时刻仅展示其中一个窗口。
- 绑定成功后，应用浮窗窗口与闪控球窗口支持用户点击触发的互相切换。
- 绑定成功后，调用任一控制器的停止接口会同时销毁应用浮窗窗口和闪控球窗口。

绑定需要同时具有`ohos.permission.USE_FLOAT_BALL`和`ohos.permission.FLOAT_VIEW`权限。

## 开发步骤

### 基础场景：启动和停止应用浮窗

1. 导入模块并声明应用浮窗控制器。
2. 使用`create()`接口创建应用浮窗控制器实例后注册状态变化事件回调。
3. 使用`setUIContext()`设置浮窗页面内容。
4. 通过`getFloatViewLimits()`获取窗口尺寸限制，设置合适的窗口大小。
5. 通过`start()`接口启动应用浮窗。
6. 可选：通过`onLimitsChange()`监听窗口限制变化，动态调整窗口尺寸。
7. 通过`stop()`停止应用浮窗。

```arkts
// FloatViewUtils.ets
import hilog from '@ohos.hilog';
import { BusinessError } from '@kit.BasicServicesKit';
import { floatView } from '@kit.ArkUI';
import { common } from '@kit.AbilityKit';

const DOMAIN: number = 0xF811;
const TAG: string = '[Sample_FloatView]';

export class FloatViewUtils {
    public static floatViewController: floatView.FloatViewController | undefined = undefined;

    public static async createFloatView(context: common.UIAbilityContext): Promise<void> {
        if (!floatView.isFloatViewEnabled()) {
            hilog.error(DOMAIN, TAG, 'Float view is not enabled on this device');
            return;
        }
        
        let config: floatView.FloatViewConfiguration = {
            context: context,
            templateType: floatView.FloatViewTemplateType.ROUNDED_RECTANGLE
        };
        
        try {
            floatView.create(config).then((controller: floatView.FloatViewController) => {
                FloatViewUtils.floatViewController = controller;
                hilog.debug(DOMAIN, TAG, 'Succeeded in creating float view controller');
            }).catch((err: BusinessError) => {
                hilog.error(DOMAIN, TAG, `Failed to create. Code: ${err.code}, Message: ${err.message}`);
            });
        } catch (e) {
            hilog.error(DOMAIN, TAG, `Create error: ${e}`);
        }
    }

    public static registerStateChangeCallback(): void {
        FloatViewUtils.floatViewController?.onStateChange((info: floatView.FloatViewStateChangeInfo) => {
            hilog.debug(DOMAIN, TAG, `State changed: ${info.state}, reason: ${info.stopReason}`);
            if (info.state === floatView.FloatViewState.STOPPED) {
                FloatViewUtils.floatViewController?.offStateChange();
                FloatViewUtils.floatViewController?.offLimitsChange();
                FloatViewUtils.floatViewController = undefined;
            }
        });
    }

    public static registerLimitsChangeCallback(): void {
        FloatViewUtils.floatViewController?.onLimitsChange((limits: floatView.FloatViewLimits) => {
            hilog.debug(DOMAIN, TAG, `Limits changed: minSize=${limits.minSize}, maxSize=${limits.maxSize}`);
        });
    }

    public static async setUIContent(path: string): Promise<void> {
        try {
            FloatViewUtils.floatViewController?.setUIContext(path).then(() => {
                hilog.debug(DOMAIN, TAG, 'Succeeded in setting UI context');
            }).catch((err: BusinessError) => {
                hilog.error(DOMAIN, TAG, `Failed to set UI. Code: ${err.code}, Message: ${err.message}`);
            });
        } catch (e) {
            hilog.error(DOMAIN, TAG, `SetUI error: ${e}`);
        }
    }

    public static async startFloatView(): Promise<void> {
        try {
            FloatViewUtils.floatViewController?.start().then(() => {
                hilog.debug(DOMAIN, TAG, 'Succeeded in starting float view');
            }).catch((err: BusinessError) => {
                hilog.error(DOMAIN, TAG, `Failed to start. Code: ${err.code}, Message: ${err.message}`);
            });
        } catch (e) {
            hilog.error(DOMAIN, TAG, `Start error: ${e}`);
        }
    }

    public static async stopFloatView(): void {
        try {
            FloatViewUtils.floatViewController?.stop().then(() => {
                hilog.debug(DOMAIN, TAG, 'Succeeded in stopping float view');
            }).catch((err: BusinessError) => {
                hilog.error(DOMAIN, TAG, `Failed to stop. Code: ${err.code}, Message: ${err.message}`);
            });
        } catch (e) {
            hilog.error(DOMAIN, TAG, `Stop error: ${e}`);
        }
    }
}
```

```arkts
// Index.ets
import hilog from '@ohos.hilog';
import { floatView } from '@kit.ArkUI';
import { FloatViewUtils } from '../util/FloatViewUtils';
import window from '@ohos.window';

const DOMAIN: number = 0xF811;
const TAG: string = '[Sample_FloatView]';

@Entry
@Component
struct Index {
    private floatViewController: floatView.FloatViewController | undefined = undefined;

    build() {
        Column({ space: 12 }) {
            Button('创建并启动应用浮窗').onClick(async () => {
                let ctx = this.getUIContext().getHostContext() as common.UIAbilityContext;
                await FloatViewUtils.createFloatView(ctx);
                FloatViewUtils.registerStateChangeCallback();
                FloatViewUtils.registerLimitsChangeCallback();
                await FloatViewUtils.setUIContent('pages/FloatViewPage');
                
                let limits: floatView.FloatViewLimits = floatView.getFloatViewLimits();
                let size: window.Size = {
                    width: limits.minSize.width + 100,
                    height: limits.minSize.height + 100
                };
                FloatViewUtils.floatViewController?.setWindowSize(size);
                
                FloatViewUtils.startFloatView();
            })

            Button('停止应用浮窗').onClick(() => {
                FloatViewUtils.stopFloatView();
            })
        }
        .width('100%')
        .height('100%')
        .justifyContent(FlexAlign.Center)
    }
}
```

```arkts
// FloatViewPage.ets
import { floatView } from '@kit.ArkUI';
import { BusinessError } from '@kit.BasicServicesKit';

@Entry
@Component
struct FloatViewPage {
    private floatViewController: floatView.FloatViewController | undefined = undefined;

    aboutToAppear() {
        this.floatViewController = FloatViewUtils.floatViewController;
    }

    build() {
        Column() {
            Text('应用浮窗内容')
                .fontSize(16)
            
            Button('恢复主窗口').onClick(() => {
                try {
                    this.floatViewController?.restoreMainWindow().then(() => {
                        console.info('Succeeded in restoring main window');
                    }).catch((err: BusinessError) => {
                        console.error(`Failed to restore. Code: ${err.code}`);
                    });
                } catch (e) {
                    console.error(`Restore error: ${e}`);
                }
            })
        }
        .width('100%')
        .height('100%')
    }
}
```

### 高级场景：与闪控球绑定使用

```arkts
// FloatViewBindDemo.ets
import hilog from '@ohos.hilog';
import { BusinessError } from '@kit.BasicServicesKit';
import { floatView, floatingBall } from '@kit.ArkUI';
import { common } from '@kit.AbilityKit';

const DOMAIN: number = 0xF811;
const TAG: string = '[Sample_FloatViewBind]';

@Entry
@Component
struct FloatViewBindDemo {
    private floatViewController: floatView.FloatViewController | undefined = undefined;
    private floatingBallController: floatingBall.FloatingBallController | undefined = undefined;

    async createControllers(context: common.UIAbilityContext): Promise<void> {
        let floatConfig: floatView.FloatViewConfiguration = {
            context: context,
            templateType: floatView.FloatViewTemplateType.ROUNDED_RECTANGLE
        };
        this.floatViewController = await floatView.create(floatConfig);

        let ballConfig: floatingBall.FloatingBallConfiguration = {
            context: context
        };
        this.floatingBallController = await floatingBall.create(ballConfig);
    }

    bindControllers(): void {
        let ballParams: floatingBall.FloatingBallParams = {
            template: floatingBall.FloatingBallTemplate.EMPHATIC,
            title: '标题',
            content: '内容'
        };

        if (this.floatViewController && this.floatingBallController) {
            floatView.bind(this.floatViewController, this.floatingBallController, ballParams)
                .then(() => {
                    hilog.debug(DOMAIN, TAG, 'Succeeded in binding');
                }).catch((err: BusinessError) => {
                    hilog.error(DOMAIN, TAG, `Bind failed. Code: ${err.code}`);
                });
        }
    }

    unbindControllers(): void {
        if (this.floatViewController && this.floatingBallController) {
            floatView.unbind(this.floatViewController, this.floatingBallController)
                .then(() => {
                    hilog.debug(DOMAIN, TAG, 'Succeeded in unbinding');
                }).catch((err: BusinessError) => {
                    hilog.error(DOMAIN, TAG, `Unbind failed. Code: ${err.code}`);
                });
        }
    }

    build() {
        Column({ space: 12 }) {
            Button('绑定浮窗和闪控球').onClick(async () => {
                let ctx = this.getUIContext().getHostContext() as common.UIAbilityContext;
                await this.createControllers(ctx);
                this.bindControllers();
            })

            Button('解绑').onClick(() => {
                this.unbindControllers();
            })
        }
        .width('100%')
        .height('100%')
        .justifyContent(FlexAlign.Center)
    }
}
```

## 状态说明

应用浮窗有以下状态：

| 状态 | 说明 |
|------|------|
| STARTED | 应用浮窗已启动并显示。 |
| HIDDEN | 应用浮窗已隐藏。 |
| STOPPED | 应用浮窗已停止。 |
| IN_SIDEBAR | 应用浮窗在侧边栏中。 |
| IN_FLOATING_BALL | 应用浮窗切换为闪控球。 |
| ERROR | 应用浮窗处于错误状态。 |

应用浮窗停止时有以下停止原因（`FloatViewStateChangeInfo.stopReason`）：

| 停止原因 | 说明 |
|----------|------|
| APP_STOP | 应用主动停止。 |
| APP_KILL_STOP | 应用进程被杀死后停止。 |
| STOP_IN_SIDEBAR | 在侧边栏被关闭。 |
| TITLE_BAR_CLICK_STOP | 标题栏点击关闭按钮。 |
| DUMPSTER_STOP | 拖入垃圾桶停止。 |
| REPLACE_STOP | 被其他应用浮窗挤占。 |
| FLOATING_BALL_STOP | 绑定状态下跟随闪控球停止。 |

矩形区域变化时有以下变化原因（`FloatViewRectChangeInfo.reason`）：

| 变化原因 | 说明 |
|----------|------|
| POSITION_CHANGE | 位置变化。 |
| SIZE_CHANGE | 大小变化。 |
| RECT_CHANGE | 位置和大小同时变化。 |

## 错误码处理

常见错误码及处理方式：

| 错误码 | 说明 | 处理步骤 |
|--------|------|----------|
| 1300030 | 重复操作应用浮窗 | 启动前检查是否已启动；停止前检查是否已停止。 |
| 1300031 | 应用浮窗状态不支持该操作 | 操作前检查当前状态。 |
| 1300032 | 恢复主窗口失败 | 引导用户先点击应用浮窗窗口，再尝试恢复。 |
| 1300033 | 启动应用浮窗失败 | 避免同时启动多个应用浮窗；确保应用存在前台窗口。 |
| 1300034 | 与其他悬浮窗口冲突 | 启动前先停止闪控球或画中画窗口。 |

---

## 置信度评分

**整体置信度:** 88

| 章节 | 置信度 | 来源 |
|------|--------|------|
| 场景介绍 | 95 | `[API]` interface.diff |
| 约束与限制 | 95 | `[API]` interface.diff |
| 接口说明 | 98 | `[API]` interface.diff |
| 交互方式 | 75 | `[CODE]` + `[推断]` 参考闪控球 |
| 应用浮窗规格 | 95 | `[API]` interface.diff |
| 模板类型 | 90 | `[API]` + `[CODE]` |
| 与闪控球联合使用 | 95 | `[API]` interface.diff |
| 开发步骤 | 85 | `[API]` + `[REF]` reference.md |
| 状态说明 | 95 | `[API]` + `[CODE]` |
| 错误码处理 | 95 | `[API]` interface.diff |

### 不确定内容说明

| 标记 | 内容 | 推断依据 | 可选验证 |
|------|------|----------|----------|
| `[推断-1]` | 拖拽自动避让系统组件 | 闪控球文档有相同描述，推断应用浮窗行为一致 | 查阅SceneBoard代码或实测 |
| `[推断-2]` | 垃圾桶区域位置 | 闪控球文档描述底部中部区域 | 实测验证 |

---

**来源文件:**
- `[API]` interface.diff (js-apis-floatView.md)
- `[CODE]` window_window_manager (commit: 2fd24b3e, 9182f321, 139b599f)
- `[REF]` reference.md (闪控球开发指导)
- `[推断]` 基于已有文档推断