# Bàn phím, con lăn và pinch trên MAUI 11 (Windows và Mac Catalyst)

Nghiên cứu cho issue #341, phục vụ map #315 (dòng C20 và A4 của [ma trận tính năng](https://github.com/jamestran1/PdfReader/issues/317#issuecomment-7523068758)). Phạm vi: .NET MAUI 11 (GA ngày 2026-11-10) trên Windows (WinUI 3) và Mac Catalyst arm64. Ngày tra cứu: 2026-12-08.

Nhãn dùng trong file:

- **[Fact]**: đã đọc trong tài liệu chính thức, mã nguồn MAUI nhánh `release/11.0.1xx`, mã nguồn SkiaSharp hoặc tài liệu Apple. Có link kèm theo.
- **[Suy luận]**: rút ra từ các fact, chưa chạy thử.
- **[Cần Mac]**: chỉ xác nhận được bằng cách chạy trên máy Mac. **[Cần Windows]**: chạy thử được trên máy Windows hiện có (không cần Mac).

## Tóm tắt

1. **Phím tắt cấp cửa sổ không gắn menu**: MAUI 11 **không có API chung**. `KeyboardAccelerator` của MAUI chỉ gắn được vào `MenuFlyoutItem`; đề xuất đưa accelerator lên mọi `VisualElement` (dotnet/maui#16202) vẫn mở, milestone ".NET 12 Planning". Phải xuống handler từng nền: WinUI `UIElement.KeyboardAccelerators` hoặc `PreviewKeyDown` trên phần tử gốc; UIKit `UIKeyCommand` (thuộc tính `KeyCommands`) hoặc `PressesBegan` trên một responder trong chuỗi responder (app delegate hoặc root view controller).
2. **Phím tắt gắn menu**: `MenuBarItem` / `MenuFlyoutItem.KeyboardAccelerators` chạy trên cả hai nền, nhưng **Ctrl không tự đổi thành Cmd** trên Mac: `Ctrl` ánh xạ thẳng sang phím Control của Mac. Phải khai báo `Cmd` riêng cho Mac (dùng `OnPlatform` hoặc `#if`). Menu bar chỉ hiện khi trang nằm trong `NavigationPage` hoặc Shell.
3. **Phím trong ô nhập**: `Entry.Completed` / `ReturnCommand` bắt Enter trên cả hai nền. `Editor.Completed` (và `Editor.ReturnCommand` mới của MAUI 11) **chỉ chạy khi mất focus**, không phải khi nhấn Enter; Enter trong `Editor` luôn xuống dòng. Không có API nào cho Esc, Shift+Enter hay Ctrl/Cmd+Enter: cần handler từng nền.
4. **Con lăn và pinch**: `PointerGestureRecognizer` không có sự kiện lăn, không có delta, không có modifier. `PinchGestureRecognizer` trên Windows đi qua `ManipulationDelta` (màn hình cảm ứng); trên Mac Catalyst, đọc mã nguồn thấy có nguy cơ chỉ phát một sự kiện cho mỗi lần pinch trên trackpad (xem mục 4.3). Phải dùng sự kiện nền: WinUI `PointerWheelChanged` (delta 120 mỗi nấc, `KeyModifiers`), UIKit `UIPanGestureRecognizer` với `AllowedScrollTypesMask` cùng `ModifierFlags`, và một `UIPinchGestureRecognizer` riêng.
5. **Khuyến nghị**: core chung giữ một bảng phím tắt thuần (`KeyChord` → lệnh) với modifier logic `Primary` (Ctrl trên Windows, Cmd trên Mac), cùng các chính sách thuần cho ô nhập và con lăn; head MAUI cài từng nền một nguồn sự kiện nhỏ (`IKeyboardInputSource`, `IViewerPointerInputSource`, behavior cho ô nhập). Trên Mac: Cmd thay Ctrl ở mọi phím tắt, Cmd+Up/Down cho trang đầu/cuối, Option+Up/Down cho trang kế/trước, pinch và Cmd+lăn để zoom.

## 0. Danh sách phím tắt hiện có trong bản WPF

Lấy từ mã nguồn trên `main` (commit 61ff994).

| # | Phím | Nơi khai báo | Hành động |
|---|---|---|---|
| K1 | Ctrl+`OemPlus`, Ctrl+`Add` (dấu + bàn số) | `MainWindow.xaml` dòng 53-54, `Window.InputBindings` | `ZoomInCommand` |
| K2 | Ctrl+`OemMinus`, Ctrl+`Subtract` | `MainWindow.xaml` dòng 55-56 | `ZoomOutCommand` |
| K3 | PageDown | `MainWindow.xaml` dòng 57 | `NextPageCommand` |
| K4 | PageUp | `MainWindow.xaml` dòng 58 | `PreviousPageCommand` |
| K5 | Ctrl+Home | `MainWindow.xaml` dòng 59 | `FirstPageCommand` |
| K6 | Ctrl+End | `MainWindow.xaml` dòng 60 | `LastPageCommand` |
| K7 | Ctrl+O | `MainWindow.xaml` dòng 61 | `OpenFileCommand` |
| K8 | Esc | `MainWindow.xaml` dòng 62 | `ClearSourcePassageCommand` |
| K9 | Ctrl+F | `MainWindow.xaml.cs` `Window_PreviewKeyDown` | `SearchBox.Focus()` + `SelectAll()` |
| K10 | Ctrl+0, Ctrl+`NumPad0` | `MainWindow.xaml.cs` `Window_PreviewKeyDown` | `PdfViewer.FitToViewport()` |
| K11 | Esc (trong viewer) | `Controls/Viewer/ViewerPointerInput.cs` `HandleKeyDown`, gắn `PreviewKeyDown` của key scope | Xoá vùng chọn chữ |
| K12 | Enter trong ô tên Workspace (popup "Tạo Workspace từ tài liệu này") | `MainWindow.xaml` dòng 330-334 | `PromoteToWorkspaceCommand` |
| K13 | Enter trong ô tìm kiếm | `MainWindow.xaml` dòng 398-400 | `Search.SearchCommand` |
| K14 | Enter trong ô "Tên Workspace mới" | `MainWindow.xaml` dòng 704-708 | `CreateWorkspaceCommand` |
| K15 | Enter trong ô chat (`AcceptsReturn="True"`, nhiều dòng) | `MainWindow.xaml` dòng 1098-1100 | `Chat.SendMessageCommand`; Shift+Enter xuống dòng **[Suy luận]**: `KeyGesture` của WPF so khớp modifier chính xác nên `Key="Enter"` không bắt Shift+Enter |
| K16 | Ctrl+Enter trong ô ghi chú | `MainWindow.xaml` dòng 1144-1146 | `Notes.SaveCommand` |
| K17 | Enter / Esc khi đổi tên tài liệu | `Controls/WorkspaceDocumentsView.xaml` dòng 52-55 | `CommitRenameCommand` / `CancelRenameCommand` |
| K18 | Enter / Esc khi đổi tên Bản soạn (kèm commit khi mất focus) | `Controls/CompositionView.xaml` dòng 107-114 | `Compositions.CommitRenameCommand` / `CancelRenameCommand` |
| K19 | Enter (không Ctrl) / Esc trong MicroEditor | `Controls/MicroEditor.xaml.cs` `EditTextBox_KeyDown` | `EditingFinished` / `EditingCancelled` |
| W1 | Ctrl+lăn | `Controls/Viewer/ViewerWheelInput.cs` (`PreviewMouseWheel`, `Keyboard.Modifiers`) | Zoom neo theo con trỏ |
| W2 | Lăn (không Ctrl) ở chế độ một trang / hai trang | `ViewerWheelInput.NavigatePage` | Lật trang khi đã chạm biên |

Các `MouseBinding` (`LeftClick`) trong `MainWindow.xaml` và `WorkspaceDocumentsView.xaml` là click chuột, ngoài phạm vi ticket này (tương đương `TapGestureRecognizer`).

## 1. Phím tắt cấp cửa sổ không gắn menu

### 1.1 MAUI 11 có gì

- **[Fact]** `KeyboardAccelerator` của MAUI chỉ gắn vào `MenuFlyoutItem`: "Keyboard accelerators can be attached to MenuFlyoutItem objects in a MenuBarItem on Mac Catalyst and Windows, and in a MenuFlyout on Windows." Trang áp dụng cho moniker `net-maui-11.0`. ([Keyboard accelerators](https://learn.microsoft.com/en-us/dotnet/maui/user-interface/keyboard-accelerators?view=net-maui-11.0))
- **[Fact]** Public API của `Microsoft.Maui.Controls` trên `release/11.0.1xx` (net-windows và net-maccatalyst) không có `KeyDown`, `KeyUp`, `KeyEventArgs` hay accelerator trên `VisualElement`. ([PublicAPI.Shipped.txt net-windows](https://github.com/dotnet/maui/blob/release/11.0.1xx/src/Controls/src/Core/PublicAPI/net-windows/PublicAPI.Shipped.txt), [net-maccatalyst](https://github.com/dotnet/maui/blob/release/11.0.1xx/src/Controls/src/Core/PublicAPI/net-maccatalyst/PublicAPI.Shipped.txt))
- **[Fact]** Trang "What's new in .NET MAUI for .NET 11" (cập nhật 2026-12-07) và trang .NET 10 không nhắc gì đến sự kiện bàn phím. MAUI 10 chỉ xoá `Accelerator` cũ để dùng `KeyboardAccelerator`. ([.NET 11](https://learn.microsoft.com/en-us/dotnet/maui/whats-new/dotnet-11), [.NET 10](https://learn.microsoft.com/en-us/dotnet/maui/whats-new/dotnet-10))
- **[Fact]** Đề xuất "Add Accelerators to all Visual Elements" ([dotnet/maui#16202](https://github.com/dotnet/maui/issues/16202), mở từ 2023-07) vẫn mở, milestone ".NET 12 Planning". Issue "Extend KeyboardAccelerator to all controls" ([#16936](https://github.com/dotnet/maui/issues/16936)) bị đóng là trùng với #16202.
- **[Fact]** Có thư viện bên thứ ba `Shiny.Controls.Keyboard.Shared` / `Shiny.Maui.Controls.Desktop` (v3.1.3 trên NuGet) quảng cáo "a Primary modifier that is Cmd on Apple and Ctrl elsewhere" và "native key sources for in-app keyboard shortcuts on ... Catalyst". Chưa đánh giá mã nguồn hay độ ổn định; chỉ ghi lại làm tham chiếu thiết kế.

Kết luận: phải viết handler từng nền.

### 1.2 Windows (WinUI 3)

- **[Fact]** `UIElement.KeyboardAccelerators` của WinUI: accelerator mặc định có phạm vi toàn cục ("the default is null, or global"). Thứ tự xử lý: PreviewKeyDown, rồi accelerator của phần tử đang focus, rồi KeyDown, bubble lên cha. "If the event isn't handled, the XAML framework looks for other unscoped app accelerators outside of the bubbling path." Khi `TextBox` có focus, accelerator dựng sẵn của nó thắng accelerator của app. Accelerator tự lặp khi giữ phím. ([Keyboard accelerators, Windows apps](https://learn.microsoft.com/en-us/windows/apps/develop/input/keyboard-accelerators))
- **[Fact]** `PreviewKeyDown` có trong Windows App SDK; đọc trạng thái Ctrl bằng `InputKeyboardSource.GetKeyStateForCurrentThread(VirtualKey.Control)` (ví dụ ngay trong trang trên).
- **[Fact]** MAUI có lifecycle event `AddWindows(w => w.OnWindowCreated(...))` trả về `Microsoft.UI.Xaml.Window`. ([PublicAPI net-windows của Core](https://github.com/dotnet/maui/blob/main/src/Core/src/PublicAPI/net-windows/PublicAPI.Shipped.txt), qua Context7)

Cách tối thiểu **[Suy luận]**: gắn `KeyboardAccelerator` (có handler `Invoked`) vào phần tử gốc của cửa sổ. Cách này giống `Window.InputBindings` của WPF nhất: ô nhập đang focus được xử lý PgUp, Home/End, Esc trước, chỉ khi nó bỏ qua thì accelerator của app mới chạy.

```csharp
// Platforms/Windows: head MAUI. Không phải mã cuối cùng, chỉ là phác thảo.
static void AttachShortcuts(Microsoft.UI.Xaml.UIElement root, IShortcutTarget target)
{
    foreach (var (chord, shortcut) in ShortcutMap.ForWindows().Entries)   // bảng thuần ở core
    {
        var ka = new Microsoft.UI.Xaml.Input.KeyboardAccelerator
        {
            Key = chord.Key.ToVirtualKey(),
            Modifiers = chord.Modifiers.ToVirtualKeyModifiers(),          // Primary -> Control
        };
        ka.Invoked += (_, e) => e.Handled = target.TryExecute(shortcut);
        root.KeyboardAccelerators.Add(ka);
    }
}
```

Lưu ý:

- **[Suy luận] [Cần Windows]** Lúc `OnWindowCreated` chạy, `window.Content` có thể chưa được gán. Phương án chắc hơn là gắn vào `PlatformView` của trang gốc khi `Loaded` / `HandlerChanged`. Cần thử.
- **[Fact]** Một `KeyboardAccelerator` không dùng chung được giữa nhiều phần tử ("KeyboardAccelerator is not shareable").
- Ctrl+F (K9) và Ctrl+0 (K10): `TextBox` không có accelerator dựng sẵn cho hai tổ hợp này **[Suy luận]**, nên đặt cùng chỗ với các phím khác; không cần `PreviewKeyDown` riêng như WPF.

### 1.3 Mac Catalyst (UIKit)

- **[Fact]** `UIKeyCommand`: mỗi responder trả về danh sách lệnh qua thuộc tính `keyCommands`; "The key commands you return from this method are applied to the entire responder chain." Phím khớp sẽ gọi action trên responder đầu tiên có action đó. ([UIKeyCommand](https://developer.apple.com/documentation/uikit/uikeycommand), [keyCommands](https://developer.apple.com/documentation/uikit/uiresponder/keycommands))
- **[Fact]** Chuỗi responder: view, root view, view controller, window, `UIWindowScene`, `UIApplication`, "and possibly to the app delegate if that object is an instance of UIResponder". ([Using responders and the responder chain](https://developer.apple.com/documentation/uikit/using-responders-and-the-responder-chain-to-handle-events))
- **[Fact]** Từ iOS 15 (và Mac Catalyst 15), sự kiện bàn phím vật lý đi tới hệ thống nhập chữ và focus **trước**, rồi mới tới key command; đặt `wantsPriorityOverSystemBehavior = true` để đảo thứ tự. ([wantsPriorityOverSystemBehavior](https://developer.apple.com/documentation/uikit/uikeycommand/wantspriorityoversystembehavior))
- **[Fact]** Có hằng cho phím đặc biệt: `UIKeyCommand.inputPageUp`, `inputPageDown`, `inputHome` (iOS/Catalyst 13.4), `inputEnd`, `inputEscape`, các phím mũi tên. ([inputPageUp](https://developer.apple.com/documentation/uikit/uikeycommand/inputpageup), [inputHome](https://developer.apple.com/documentation/uikit/uikeycommand/inputhome), [inputEscape](https://developer.apple.com/documentation/uikit/uikeycommand/inputescape))
- **[Fact]** `pressesBegan(_:with:)` có trên Mac Catalyst 13.1; `UIPress.key` cho biết phím, `UIKey.modifierFlags` cho biết modifier (Catalyst 13.4). Mặc định chuyển tiếp lên chuỗi responder. ([pressesBegan](https://developer.apple.com/documentation/uikit/uiresponder/pressesbegan(_:with:)), [UIKey.modifierFlags](https://developer.apple.com/documentation/uikit/uikey/modifierflags))
- **[Fact]** `UIScrollView.allowsKeyboardScrolling` (Catalyst 17, mặc định `true`): scroll view đang focus tự cuộn bằng Page Up/Down, Home/End và mũi tên. ([allowsKeyboardScrolling](https://developer.apple.com/documentation/uikit/uiscrollview/allowskeyboardscrolling))
- **[Fact]** `MauiUIApplicationDelegate` là `UIResponder` (là app delegate của MAUI), đã override `BuildMenu`, `CanPerform`, `ValidateCommand` để dựng menu bar. Lớp `AppDelegate` của app kế thừa nó. ([MauiUIApplicationDelegate.Menu.cs](https://github.com/dotnet/maui/blob/release/11.0.1xx/src/Core/src/Platform/iOS/MauiUIApplicationDelegate.Menu.cs))

Cách tối thiểu **[Suy luận]**: override `KeyCommands` trên `AppDelegate` (cuối chuỗi responder, nên ô nhập và scroll view đang focus được xử lý trước).

```csharp
// Platforms/MacCatalyst/AppDelegate.cs: phác thảo.
public class AppDelegate : MauiUIApplicationDelegate
{
    UIKeyCommand[]? _commands;
    protected override MauiApp CreateMauiApp() => MauiProgram.CreateMauiApp();

    public override UIKeyCommand[] KeyCommands => _commands ??= ShortcutMap.ForMac().Entries
        .Select(e => UIKeyCommand.Create(e.Chord.Key.ToUIKeyInput(),             // "" hoặc UIKeyCommand.PageUp...
                                         e.Chord.Modifiers.ToUIKeyModifierFlags(), // Primary -> Command
                                         new Selector("onShortcut:")))
        .ToArray();

    [Export("onShortcut:")]
    void OnShortcut(UIKeyCommand command) { /* tra ngược KeyChord -> lệnh, gọi IShortcutTarget */ }
}
```

Lưu ý:

- **[Cần Mac]** Key command không có modifier (PgUp/PgDn, Esc) đặt ở app delegate có chạy khi focus đang nằm trong canvas Skia (không phải ô nhập) hay không, và có bị `UIScrollView` (nếu viewer dùng `ScrollView`) nuốt trước vì `allowsKeyboardScrolling` hay không. Nếu bị nuốt: hoặc tắt `allowsKeyboardScrolling` trên scroll view của viewer, hoặc đặt `WantsPriorityOverSystemBehavior = true` kèm kiểm tra "first responder không phải ô nhập" trong `CanPerform`.
- **[Cần Mac]** Phím tắt có Cmd nên đi qua menu bar (mục 2) để hiện trong menu theo quy ước Mac; key command trong `KeyCommands` mà không có trong menu thì vẫn chạy nhưng không hiện ra cho người dùng **[Suy luận]**.

## 2. Phím tắt gắn menu và menu bar của Mac

- **[Fact]** `KeyboardAcceleratorModifiers`: `None`, `Shift`, `Ctrl` ("the Control modifier on Mac Catalyst and Windows"), `Alt` ("the Option modifier on Mac Catalyst, and the Menu modifier on Windows"), `Cmd` ("the Command modifier on Mac Catalyst"), `Windows`. Tài liệu hướng dẫn dùng `OnPlatform` để đặt modifier khác nhau theo nền. ([Keyboard accelerators](https://learn.microsoft.com/en-us/dotnet/maui/user-interface/keyboard-accelerators?view=net-maui-11.0))
- **[Fact]** Mã nguồn MAUI 11 xác nhận **không có ánh xạ Ctrl sang Cmd**: trên iOS/Catalyst `Ctrl` thành `UIKeyModifierFlags.Control`, `Cmd` thành `UIKeyModifierFlags.Command`. ([KeyboardAcceleratorExtensions.cs iOS](https://github.com/dotnet/maui/blob/release/11.0.1xx/src/Core/src/Platform/iOS/KeyboardAcceleratorExtensions.cs)) Trên Windows, `Cmd` bị bỏ qua hoàn toàn (không có nhánh nào ánh xạ nó). ([KeyboardAcceleratorExtensions.cs Windows](https://github.com/dotnet/maui/blob/release/11.0.1xx/src/Core/src/Platform/Windows/KeyboardAcceleratorExtensions.cs))
  - **[Suy luận]** Hệ quả: khai báo `Modifiers="Ctrl,Cmd"` cho cả hai nền là sai: trên Windows thành Ctrl, nhưng trên Mac đòi giữ **cả** Control và Command. Phải tách theo nền.
- **[Fact]** Trên Mac Catalyst chỉ accelerator **đầu tiên** của mỗi `MenuFlyoutItem` có tác dụng; trên Windows tất cả đều chạy. Hệ quả cho K1/K2: trên Windows khai báo được cả `OemPlus` lẫn `Add`; trên Mac chỉ một.
- **[Fact]** Phím đặc biệt trên Windows dùng tên `VirtualKey`; trên Mac dùng chuỗi của Apple (vd `UIKeyInputF1`). Windows hỗ trợ accelerator một phím (Esc, F2...), Mac hỗ trợ cả một phím lẫn có modifier.
- **[Fact]** Lỗi "Cmd+Shift với chữ in hoa làm hỏng cả menu" trên Mac ([#35279](https://github.com/dotnet/maui/issues/35279)) đã được sửa bằng cách đổi chữ cái sang chữ thường ([PR #35318](https://github.com/dotnet/maui/pull/35318), merge 2026-05-11); bản sửa có trên `release/11.0.1xx`.
- **[Fact]** Menu bar chỉ hiện khi `ContentPage` "hosted in a NavigationPage or a Shell app". Trên Mac, mục menu được thêm vào menu bar hệ thống; Mac không hiện icon trên mục menu. `MenuBarItem` có `Text`, `IsEnabled`, không có `IsVisible`. ([Menu bar](https://learn.microsoft.com/en-us/dotnet/maui/user-interface/menu-bar?view=net-maui-11.0))
- **[Fact]** Mục menu bị disable thì accelerator cũng bị disable (cả hai nền).

**[Suy luận]** Hệ quả cho Trí Thư: trên Windows, `MenuBarItems` sẽ vẽ một thanh menu WinUI trong cửa sổ, lạc với giao diện Material hiện tại, nên Windows dùng accelerator ở phần tử gốc (mục 1.2). Trên Mac, menu bar hệ thống luôn có, nên đưa các lệnh có Cmd vào đó (File > Mở…, Edit > Tìm, View > Phóng to / Thu nhỏ / Vừa khung, Go > Trang đầu / Trang cuối), khai báo `MenuBarItems` chỉ khi `#if MACCATALYST`. Ràng buộc: trang chính phải nằm trong `NavigationPage` hoặc Shell; ghi lại cho ticket kiến trúc shell của bản MAUI.

## 3. Phím trong ô nhập

### 3.1 Entry (một dòng): ô tìm kiếm, tên Workspace, đổi tên

- **[Fact]** `Entry.Completed` chạy khi nhấn Return; sau đó `ReturnCommand` chạy với `ReturnCommandParameter`. ([Entry](https://learn.microsoft.com/en-us/dotnet/maui/user-interface/controls/entry?view=net-maui-11.0))
- **[Fact]** Windows: handler bắt `KeyUp` của `VirtualKey.Enter`, chỉ khi trước đó có `KeyDown` Enter thật. Nhờ vậy Enter dùng để chốt ứng viên IME không kích hoạt `Completed` ([PR #36577](https://github.com/dotnet/maui/pull/36577), merge 2026-07-26). Handler **không kiểm modifier**, nên Ctrl+Enter, Shift+Enter cũng kích hoạt `Completed`. Tài liệu nói Tab trên Windows cũng kích hoạt `Completed`, nhưng mã nguồn `release/11.0.1xx` chỉ thấy Enter. ([EntryHandler.Windows.cs](https://github.com/dotnet/maui/blob/release/11.0.1xx/src/Core/src/Handlers/Entry/EntryHandler.Windows.cs))
- **[Fact]** Mac Catalyst: `UITextField.ShouldReturn` gọi `Completed` và trả `false`. ([EntryHandler.iOS.cs](https://github.com/dotnet/maui/blob/release/11.0.1xx/src/Core/src/Handlers/Entry/EntryHandler.iOS.cs))
- **[Fact]** Không có API cho Esc.

Ánh xạ: K12, K13, K14 và phần Enter của K17, K18 dùng thẳng `ReturnCommand` trên cả hai nền. Phần Esc của K17, K18 cần handler: Windows `PlatformView.KeyDown` (`TextBox`) với `VirtualKey.Escape`; Mac một lớp con `MauiTextField` override `PressesBegan` (hoặc `KeyCommands` với `UIKeyCommand.inputEscape`), tạo qua `EntryHandler` tuỳ biến **[Suy luận]**. Commit khi mất focus (K18) dùng `Unfocused`.

- **[Cần Mac]** Gõ tiếng Việt bằng bộ gõ Telex có sẵn của macOS dùng marked text; Return lúc đang có marked text có gọi `ShouldReturn` (và do đó gửi tìm kiếm khi chữ chưa chốt) hay không.

### 3.2 Editor (nhiều dòng): ô chat (K15), ô ghi chú (K16), MicroEditor (K19)

- **[Fact]** Tài liệu tự mâu thuẫn: đầu trang nói `Completed` "is raised when the user finalizes text in the Editor with the return key", phần sau nói "only raised on Windows when the user has ended input by pressing the Tab key on the keyboard, or by focusing another control". MAUI 11 thêm `Editor.ReturnCommand` / `ReturnCommandParameter`, "executed whenever the Completed event is raised" ([Editor](https://learn.microsoft.com/en-us/dotnet/maui/user-interface/controls/editor?view=net-maui-11.0), [PR #32167](https://github.com/dotnet/maui/pull/32167)).
- **[Fact]** Mã nguồn quyết định: Windows tạo `TextBox` với `AcceptsReturn = true` và gọi `Completed` trong `LostFocus` ([EditorHandler.Windows.cs](https://github.com/dotnet/maui/blob/release/11.0.1xx/src/Core/src/Handlers/Editor/EditorHandler.Windows.cs)); Mac gọi `Completed` trong sự kiện `Ended` của `UITextView` (mất focus) ([EditorHandler.iOS.cs](https://github.com/dotnet/maui/blob/release/11.0.1xx/src/Core/src/Handlers/Editor/EditorHandler.iOS.cs)). Kết luận: **Enter trong `Editor` luôn xuống dòng, `Completed` và `ReturnCommand` không dùng được để gửi**.
- **[Fact]** Trên Windows, `Editor.Text` dùng `\r` làm ký tự xuống dòng.

Cách tối thiểu **[Suy luận]**: một behavior MAUI (hoặc `EditorHandler.Mapper.AppendToMapping`) cài từng nền, gọi một chính sách thuần ở core.

- **Windows**: đăng ký `PreviewKeyDown` trên `TextBox` nền (sự kiện preview chạy trước khi `TextBox` chèn xuống dòng). Nếu `e.Key == VirtualKey.Enter` thì đọc Shift/Ctrl bằng `InputKeyboardSource.GetKeyStateForCurrentThread`, hỏi chính sách: Gửi (Enter trơn ở ô chat), Lưu (Ctrl+Enter ở ô ghi chú), Huỷ (Esc ở MicroEditor), hay để mặc định; nếu có hành động thì `e.Handled = true`. Khi IME đang soạn, phím đến dưới dạng `VirtualKey.ProcessKey` chứ không phải `Enter` (đúng với nhận xét trong PR #36577), nên điều kiện `Key == Enter` tự loại trường hợp chốt IME **[Suy luận] [Cần Windows]** với bộ gõ Telex có sẵn của Windows; các bộ gõ như Unikey, EVKey gửi phím trực tiếp, không có composition **[Suy luận]**.
- **Mac**: lớp con `MauiTextView` (tạo qua `EditorHandler` tuỳ biến). Hai phương án, đều **[Cần Mac]**:
  1. Override `PressesBegan`: nếu `press.Key.KeyCode == UIKeyboardHidUsage.KeyboardReturnOrEnter`, `MarkedTextRange == null` và chính sách trả về hành động thì xử lý và **không** gọi `base`; ngược lại gọi `base`. Chưa rõ việc không gọi `base` có chặn được `UITextView` chèn xuống dòng hay không, vì từ iOS 15 hệ thống nhập chữ nhận phím trước.
  2. Trả về `KeyCommands` gồm Return (không modifier) và Cmd+Return với `WantsPriorityOverSystemBehavior = true`, để key command chạy trước hệ thống nhập chữ (đã có trong tài liệu Apple). Nhược điểm: lệnh chạy cả khi đang có marked text, nên action phải kiểm `MarkedTextRange` và, nếu đang soạn, tự chốt chữ (vd `UnmarkText()`) thay vì gửi.
- **[Fact]** `UITextInput.markedTextRange` là `nil` khi không có marked text ("provisionally inserted text that requires user confirmation; it occurs in multistage text input"). ([markedTextRange](https://developer.apple.com/documentation/uikit/uitextinput/markedtextrange))

## 4. Con lăn kèm modifier và pinch

### 4.1 PointerGestureRecognizer

- **[Fact]** Sự kiện: `PointerEntered`, `PointerExited`, `PointerMoved`, `PointerPressed`, `PointerReleased`. `PointerEventArgs` chỉ có `GetPosition`, `Button` và `PlatformArgs`. Không có sự kiện lăn, không có delta, không có modifier. ([Pointer gesture](https://learn.microsoft.com/en-us/dotnet/maui/fundamentals/gestures/pointer?view=net-maui-11.0), PublicAPI net-windows `release/11.0.1xx`)
- **[Fact]** Trên Windows, gesture manager của MAUI đăng ký `PointerEntered/Moved/Pressed...` nhưng không đăng ký `PointerWheelChanged` ([GesturePlatformManager.Windows.cs](https://github.com/dotnet/maui/blob/release/11.0.1xx/src/Controls/src/Core/Platform/GestureManager/GesturePlatformManager.Windows.cs)). Trên Mac, `PointerGestureRecognizer` dùng `UIHoverGestureRecognizer`, còn `PanGestureRecognizer` tạo `UIPanGestureRecognizer` mà không đặt `AllowedScrollTypesMask` ([GesturePlatformManager.iOS.cs](https://github.com/dotnet/maui/blob/release/11.0.1xx/src/Controls/src/Core/Platform/GestureManager/GesturePlatformManager.iOS.cs)), nên cả hai không nhận con lăn hay cuộn hai ngón.

### 4.2 Con lăn: sự kiện nền nào cho delta và modifier

- **Windows [Fact]**: `UIElement.PointerWheelChanged`; delta là `e.GetCurrentPoint(el).Properties.MouseWheelDelta` (120 = một nấc, dương là lăn ra xa người dùng; có `IsHorizontalMouseWheel`), modifier là `PointerRoutedEventArgs.KeyModifiers` (`VirtualKeyModifiers`). ([MouseWheelDelta](https://learn.microsoft.com/en-us/windows/windows-app-sdk/api/winrt/microsoft.ui.input.pointerpointproperties.mousewheeldelta), [KeyModifiers](https://learn.microsoft.com/en-us/windows/windows-app-sdk/api/winrt/microsoft.ui.xaml.input.pointerroutedeventargs.keymodifiers)). Cùng đơn vị 120 với `MouseWheelEventArgs.Delta` của WPF, nên `ViewerWheelMath.NextZoom` dùng lại được nguyên vẹn **[Suy luận]**.
- **Mac [Fact]**: `UIPanGestureRecognizer.allowedScrollTypesMask` "enables the pan gesture to recognize scroll events, like a mouse scroll movement or a two-finger scroll on a track pad" (Catalyst 13.4); `.continuous` cho trackpad, `.all` thêm cả con lăn rời. `UIGestureRecognizer.modifierFlags` (Catalyst 13.4) cho biết modifier, lấy "from the last event processed". ([allowedScrollTypesMask](https://developer.apple.com/documentation/uikit/uipangesturerecognizer/allowedscrolltypesmask), [modifierFlags](https://developer.apple.com/documentation/uikit/uigesturerecognizer/modifierflags), [WWDC20 10094](https://developer.apple.com/videos/play/wwdc2020/10094/)). Delta là `TranslationInView` tính bằng point, liên tục với trackpad: phải quy đổi sang "nấc" trước khi đưa vào `ViewerWheelMath` **[Suy luận]**.
- **SkiaSharp [Fact]**: `SKCanvasView.Touch` (khi `EnableTouchEvents = true`) có `SKTouchAction.WheelChanged` và `SKTouchEventArgs.WheelDelta`, nhưng chỉ trên Windows (handler đăng ký `PointerWheelChanged`); handler Apple là một `UIGestureRecognizer` theo touch, không có nhánh lăn. `SKTouchEventArgs` không có modifier. ([SKTouchHandler Windows](https://github.com/mono/SkiaSharp/blob/main/source/SkiaSharp.Views.Maui/SkiaSharp.Views.Maui.Core/Platform/Windows/SKTouchHandler.cs), [SKTouchHandler Apple](https://github.com/mono/SkiaSharp/blob/main/source/SkiaSharp.Views.Maui/SkiaSharp.Views.Maui.Core/Platform/Apple/SKTouchHandler.cs), [SKTouchEventArgs](https://github.com/mono/SkiaSharp/blob/main/source/SkiaSharp.Views.Maui/SkiaSharp.Views.Maui.Core/SKTouchEventArgs.cs); nhánh `main`, bản phát hành gần nhất v4.159.0 ngày 2026-12-02.) Kết luận: không dựa vào `SKTouchEventArgs` cho Ctrl/Cmd+lăn.
- **[Fact]** macOS có tuỳ chọn trợ năng "Use scroll gesture with modifier keys to zoom", người dùng chọn Control, Option hoặc Command. Khi bật, tổ hợp modifier+lăn đó zoom cả màn hình. Trang Apple không nói mặc định là phím nào. ([Zoom settings](https://support.apple.com/guide/mac-help/change-zoom-settings-for-accessibility-mh40579/mac)) **[Cần Mac]** App có nhận được sự kiện khi tuỳ chọn này bật hay không.

### 4.3 Pinch

- **[Fact]** `PinchGestureUpdatedEventArgs` có `Scale`, `ScaleOrigin`, `Status`; tài liệu không nhắc trackpad. ([Pinch gesture](https://learn.microsoft.com/en-us/dotnet/maui/fundamentals/gestures/pinch?view=net-maui-11.0))
- **Windows [Fact]**: MAUI dựng pinch từ `ManipulationDelta` của WinUI (`HandlePinch(ManipulationDeltaRoutedEventArgs ...)`), tức là thao tác hai ngón trên màn hình cảm ứng. **[Suy luận] [Cần Windows]** Pinch trên touchpad chính xác (precision touchpad) không chắc sinh manipulation event; nhiều khả năng đến dưới dạng Ctrl+lăn, khi đó nhánh `PointerWheelChanged` ở trên đã zoom được. Thử trên laptop Windows.
- **Mac [Fact]**: Apple: "Handling pinch and rotate trackpad gestures is even easier. Just use UIPinchGestureRecognizer". Khi app hỗ trợ indirect input, pinch được điều khiển bằng sự kiện `transform`, lúc đó `numberOfTouches` trả 0. Nếu Info.plist không có khoá `UIApplicationSupportsIndirectInputEvents` thì từ iOS 17 hệ thống mặc định coi như `YES`. ([WWDC20 10094](https://developer.apple.com/videos/play/wwdc2020/10094/), [UIApplicationSupportsIndirectInputEvents](https://developer.apple.com/documentation/bundleresources/information-property-list/uiapplicationsupportsindirectinputevents)). MAUI 11 đặt Mac Catalyst tối thiểu là 17 (trang What's new .NET 11). Template Mac Catalyst của MAUI không khai báo khoá này ([Info.plist template](https://github.com/dotnet/maui/blob/release/11.0.1xx/src/Templates/src/templates/maui-mobile/Platforms/MacCatalyst/Info.plist)).
- **[Fact]** Mã pinch của MAUI trên iOS/Catalyst: ở `Began`, `if (r.NumberOfTouches < 2) return;` (không gửi `Started`); ở `Changed`, `if (r.NumberOfTouches < 2 && IsPinching)` thì ép kết thúc. ([GesturePlatformManager.iOS.cs](https://github.com/dotnet/maui/blob/release/11.0.1xx/src/Controls/src/Core/Platform/GestureManager/GesturePlatformManager.iOS.cs), dòng khoảng 300-350)
  - **[Suy luận] [Cần Mac]** Với pinch trên trackpad điều khiển bằng `transform` (0 touch): không có `Started`, `Changed` đầu tiên gửi một `Running` (lúc này `IsPinching` mới thành `true`), `Changed` kế tiếp thấy 0 touch nên ép `Ended`. Tức là mỗi lần pinch chỉ ra một bước zoom. Trang Apple về khoá Info.plist chỉ liệt kê iOS, iPadOS, visionOS, không liệt kê Mac Catalyst, nên chưa chắc Catalyst có mặc định `YES`. Đây là điểm quan trọng nhất cần chạy trên Mac.
  - Phương án an toàn **[Suy luận]**: tự gắn một `UIPinchGestureRecognizer` vào platform view của canvas (dùng `Scale` và `LocationInView`, không đụng `NumberOfTouches`), bỏ qua `PinchGestureRecognizer` của MAUI. Phương án phụ: đặt `UIApplicationSupportsIndirectInputEvents = NO` để quay về chạm giả lập hai ngón, đánh đổi theo cảnh báo của Apple.

## 5. Khuyến nghị

### 5.1 Hình dạng abstraction cho core chung

Nguyên tắc: logic (bảng phím, chính sách ô nhập, toán zoom) nằm ở core, thuần, test được bằng xUnit (CS-1, CS-8, TEST-2); head MAUI chỉ dịch sự kiện nền sang kiểu của core (CS-11: đi qua interface). Phác thảo **[Suy luận]**:

```csharp
// Core: thuần, không tham chiếu MAUI/WinUI/UIKit.
[Flags] public enum KeyModifiers { None = 0, Shift = 1, Primary = 2, Alt = 4, Control = 8 }
// Primary: Ctrl trên Windows, Cmd trên Mac. Control: phím Control vật lý trên Mac (hiếm khi dùng, HIG khuyên tránh).

public enum InputKey { O, F, Plus, Minus, D0, PageUp, PageDown, Home, End, Up, Down, Escape, Enter /* ... */ }
public readonly record struct KeyChord(InputKey Key, KeyModifiers Modifiers);

public enum AppShortcut { OpenFile, FocusSearch, ZoomIn, ZoomOut, FitToViewport,
                          NextPage, PreviousPage, FirstPage, LastPage, Dismiss }

public sealed class ShortcutMap            // bảng thuần, mỗi nền một bảng
{
    public IReadOnlyList<(KeyChord Chord, AppShortcut Shortcut)> Entries { get; }
    public AppShortcut? Resolve(KeyChord chord);
    public static ShortcutMap ForWindows();
    public static ShortcutMap ForMac();
}

public interface IShortcutTarget { bool TryExecute(AppShortcut shortcut); }  // MainViewModel cài, gọi các RelayCommand

// Ô nhập: chính sách thuần, gọi từ behavior từng nền.
public enum TextInputMode { SubmitOnEnter /* chat: Shift+Enter xuống dòng */, SaveOnPrimaryEnter /* ghi chú */,
                            CommitOrCancel /* đổi tên, MicroEditor */ }
public enum TextInputAction { None, Submit, Save, Cancel }
public static class TextInputKeyPolicy
{
    public static TextInputAction Resolve(TextInputMode mode, KeyChord chord, bool isComposing);
}

// Con lăn / pinch: head chuẩn hoá đơn vị trước khi vào core.
public readonly record struct WheelInput(double Notches, bool IsZoomModifier, double X, double Y);
public readonly record struct MagnifyInput(double ScaleDelta, double OriginX, double OriginY, GesturePhase Phase);

// Head MAUI cài từng nền.
public interface IKeyboardInputSource { event EventHandler<KeyChordEventArgs> KeyPressed; }   // có Handled
public interface IViewerPointerInputSource
{
    event EventHandler<WheelInput> Wheel;
    event EventHandler<MagnifyInput> Magnify;
}
```

- Windows cài `IKeyboardInputSource` bằng `KeyboardAccelerators` trên phần tử gốc (mục 1.2); Mac bằng `KeyCommands` ở `AppDelegate` cộng `MenuBarItems` cho lệnh có Cmd (mục 1.3, 2). Với bảng tĩnh, head có thể đọc thẳng `ShortcutMap.Entries` để đăng ký, không cần sự kiện thô.
- `IsZoomModifier` do head quyết định: Windows là Ctrl, Mac là Cmd. `ViewerWheelInput.HandleWheel(int delta, bool isCtrlDown, Point)` hiện có đã gần đúng dạng này; chỉ cần đổi tên tham số và nhận `Notches` (Windows: `MouseWheelDelta / 120`; Mac: translation quy đổi).
- `isComposing`: Windows là `Key == ProcessKey`, Mac là `MarkedTextRange != null`. Đưa vào chính sách để test được trường hợp gõ tiếng Việt.
- Gợi ý hiển thị phím (tooltip, nhãn "Viết ghi chú (Ctrl+Enter để lưu)") nên sinh từ `KeyChord` theo nền: Windows "Ctrl+Enter", Mac "⌘↩" **[Suy luận]**; hiện hint đang hardcode trong `MainWindow.xaml` dòng 1142.

### 5.2 Phím nào đổi trên Mac

Nguồn quy ước: [HIG Keyboards](https://developer.apple.com/design/human-interface-guidelines/keyboards) ("Prefer the Command key as the main modifier key in a custom keyboard shortcut"; "Avoid using the Control key as a modifier"; Command-Period "Cancel an operation"; Esc "Cancel the current action or process"; Option-Command-Equal sign / Hyphen "Zoom in/out when screen zooming is on"), [Mac keyboard shortcuts](https://support.apple.com/en-us/102650) (Fn+Up/Down là Page Up/Down, Fn+Left/Right là Home/End, Command+Up/Down về đầu/cuối tài liệu; trên bàn phím Windows thì Ctrl thay Command), [Preview keyboard shortcuts](https://support.apple.com/guide/preview/keyboard-shortcuts-cpprvw0003/mac) (Option-Up/Down sang trang, Option-Command-Plus/Minus zoom, Option-Command-0 kích thước thật, Option-Command-9 vừa cửa sổ).

| Lệnh | WPF / Windows MAUI | Mac Catalyst (đề xuất) | Ghi chú |
|---|---|---|---|
| Mở tệp (K7) | Ctrl+O | Cmd+O | Đặt trong menu File |
| Tìm (K9) | Ctrl+F | Cmd+F | Menu Edit; focus ô tìm |
| Phóng to (K1) | Ctrl+= / Ctrl+numpad + | Cmd+= | Chỉ một accelerator có tác dụng trên Mac. Preview dùng Option-Cmd-+, nhưng HIG dành Option-Cmd-= cho zoom màn hình khi bật trợ năng, nên chọn Cmd+= **[Suy luận]** |
| Thu nhỏ (K2) | Ctrl+- | Cmd+- | |
| Vừa khung (K10) | Ctrl+0 | Cmd+0 | Preview dùng Cmd+0 cho "kích thước thật" và Option-Cmd-9 cho "vừa cửa sổ"; giữ Cmd+0 để thống nhất với Windows là **quyết định mở** |
| Trang kế / trước (K3, K4) | PgDn / PgUp | PgDn / PgUp (Fn+Down/Up) và Option+Down / Option+Up | Laptop Mac không có phím PgUp/PgDn riêng |
| Trang đầu / cuối (K5, K6) | Ctrl+Home / Ctrl+End | Cmd+Up / Cmd+Down, và Home / End (Fn+Left/Right) | Chỉ khi focus không ở ô nhập (trong ô nhập Cmd+Up/Down di chuyển con trỏ) |
| Bỏ chọn, đóng đoạn nguồn (K8, K11) | Esc | Esc (có thể thêm Cmd+.) | |
| Gửi chat (K15) | Enter; Shift+Enter xuống dòng | Return; Shift+Return xuống dòng | Không đổi |
| Lưu ghi chú (K16) | Ctrl+Enter | Cmd+Return | |
| Đổi tên, MicroEditor (K17-K19) | Enter / Esc | Return / Esc | Không đổi |
| Zoom bằng lăn (W1) | Ctrl+lăn | Pinch trên trackpad, và Cmd+lăn cho chuột rời | Không dùng Control+lăn (HIG tránh Control; có thể trùng zoom trợ năng) |
| Lật trang bằng lăn (W2) | Lăn | Lăn / cuộn hai ngón | Ngưỡng cho cuộn liên tục từ trackpad cần chỉnh riêng |

Không dùng trên Mac vì hệ thống đã giữ: Cmd+H, Cmd+Q, Cmd+M, Cmd+W, Cmd+, (Mac keyboard shortcuts).

## Khoảng trống chỉ xác nhận được trên Mac

1. Pinch trên trackpad với `PinchGestureRecognizer` của MAUI 11 có ra chuỗi sự kiện liên tục hay chỉ một bước (mục 4.3); Catalyst có mặc định `UIApplicationSupportsIndirectInputEvents = YES` hay không.
2. `UIPanGestureRecognizer` với `AllowedScrollTypesMask` gắn vào canvas nằm trong `ScrollView` có nhận được con lăn trước scroll view hay không; `ModifierFlags` có chứa Command lúc Cmd+lăn hay không.
3. Key command không modifier (PgUp/PgDn, Esc) ở `AppDelegate` có chạy khi focus ở canvas, có bị `allowsKeyboardScrolling` nuốt hay không.
4. Chặn Return trong `UITextView` (ô chat, ô ghi chú): `PressesBegan` không gọi `base` hay `KeyCommands` với `WantsPriorityOverSystemBehavior`, phương án nào chặn được dòng mới mà vẫn để bộ gõ Telex của macOS chốt chữ.
5. Return trong `Entry` khi đang có marked text tiếng Việt có kích hoạt `ShouldReturn` không.
6. Cmd+lăn khi tuỳ chọn trợ năng "zoom bằng phím bổ trợ khi cuộn" của macOS đang bật.
7. Menu bar MAUI trên Mac với các mục Cmd+=, Cmd+-, Cmd+0, Cmd+Up/Down, và mục một phím (nếu đưa PgUp vào menu).

## Khoảng trống kiểm được trên Windows (không cần Mac)

1. Gắn `KeyboardAccelerators` ở phần tử gốc: thời điểm `window.Content` sẵn sàng; ô nhập đang focus có giữ được PgUp/Home/End như WPF không.
2. `PreviewKeyDown` trên `TextBox` của `Editor` chặn được Enter để gửi; Enter chốt ứng viên của bộ gõ tiếng Việt có sẵn của Windows đến dưới dạng `ProcessKey`.
3. Pinch trên precision touchpad: có sinh `ManipulationDelta` hay đến dưới dạng Ctrl+lăn.
4. `PointerWheelChanged` trên canvas nằm trong `ScrollView` của WinUI có tới trước khi `ScrollViewer` cuộn hay không (để Ctrl+lăn không vừa zoom vừa cuộn).
