# Wezterm配置文件

## Windows

```lua
-- ============================================================
--  WezTerm 配置 (Windows) · Maple Mono NF CN · Catppuccin Mocha
--  放置位置: %USERPROFILE%\.wezterm.lua
--       或: %USERPROFILE%\.config\wezterm\wezterm.lua
-- ============================================================
local wezterm = require 'wezterm'
local act = wezterm.action
local config = wezterm.config_builder()

-- ---------- 主题色板 (Catppuccin Mocha) ----------
local theme = {
  crust    = '#11111b',
  base     = '#1e1e2e',
  surface0 = '#313244',
  surface1 = '#45475a',
  text     = '#cdd6f4',
  blue     = '#89b4fa',
  mauve    = '#cba6f7',
  green    = '#a6e3a1',
  peach    = '#fab387',
  red      = '#f38ba8',
}

-- ============================================================
-- 1. 字体
-- ============================================================
config.font = wezterm.font_with_fallback {
  'Maple Mono NF CN',      -- 主字体 (含 Nerd Font 图标 + 中文)
  'Segoe UI Emoji',        -- 彩色 emoji
  'Microsoft YaHei UI',    -- 中文兜底
}
config.font_size = 13.0
config.line_height = 1.05
config.adjust_window_size_when_changing_font_size = false

-- Maple Mono 的 OpenType 特性, 按需取消注释 (具体可用项见 Maple Mono 文档)
-- config.harfbuzz_features = { 'calt=1', 'zero=1', 'cv01=1' }

-- 中文输入法
config.use_ime = true
config.ime_preedit_rendering = 'Builtin'

-- ============================================================
-- 2. 外观
-- ============================================================
config.color_scheme = 'Catppuccin Mocha'

-- 半透明 + 亚克力模糊。如果拖动/缩放窗口时卡顿, 删掉 win32_system_backdrop 这一行
config.window_background_opacity = 0.92
config.win32_system_backdrop = 'Acrylic'

-- 保留 Windows 原生标题栏 (最小化/最大化/关闭按钮、Win+方向键贴靠、Aero Snap 都可用)
-- 想要无边框极简风格, 改成 'RESIZE'; 想把按钮并入标签栏, 改成 'INTEGRATED_BUTTONS|RESIZE'
config.window_decorations = 'TITLE | RESIZE'
config.window_padding = { left = 14, right = 14, top = 10, bottom = 6 }
config.initial_cols = 130
config.initial_rows = 36

config.inactive_pane_hsb = { saturation = 0.9, brightness = 0.7 }

-- 光标
config.default_cursor_style = 'BlinkingBar'
config.cursor_blink_rate = 600
config.cursor_blink_ease_in = 'Constant'
config.cursor_blink_ease_out = 'Constant'

-- 响铃: 视觉闪一下, 不发声
config.audible_bell = 'Disabled'
config.visual_bell = {
  fade_in_duration_ms = 75,
  fade_out_duration_ms = 75,
  target = 'CursorColor',
}

-- ============================================================
-- 3. 标签栏
-- ============================================================
config.use_fancy_tab_bar = false
config.tab_bar_at_bottom = false
config.hide_tab_bar_if_only_one_tab = false
config.show_new_tab_button_in_tab_bar = false
config.tab_max_width = 32
config.colors = {
  tab_bar = { background = theme.crust },
}

local function basename(path)
  return (path:gsub('(.*[/\\])(.*)', '%2'):gsub('%.exe$', ''))
end

wezterm.on('format-tab-title', function(tab, _, _, _, hover, max_width)
  local bg, fg
  if tab.is_active then
    bg, fg = theme.blue, theme.crust
  elseif hover then
    bg, fg = theme.surface1, theme.text
  else
    bg, fg = theme.surface0, theme.text
  end

  local title = tab.tab_title
  if not title or #title == 0 then
    local proc = tab.active_pane.foreground_process_name or ''
    title = (#proc > 0) and basename(proc) or tab.active_pane.title
  end
  title = wezterm.truncate_right(title, max_width - 8)

  local zoom = ''
  for _, p in ipairs(tab.panes or {}) do
    if p.is_zoomed then zoom = ' ' .. wezterm.nerdfonts.md_magnify_plus_outline break end
  end

  return {
    { Background = { Color = theme.crust } },
    { Foreground = { Color = bg } },
    { Text = wezterm.nerdfonts.ple_left_half_circle_thick },
    { Background = { Color = bg } },
    { Foreground = { Color = fg } },
    { Attribute = { Intensity = tab.is_active and 'Bold' or 'Normal' } },
    { Text = ' ' .. (tab.tab_index + 1) .. ' ' .. title .. zoom .. ' ' },
    { Background = { Color = theme.crust } },
    { Foreground = { Color = bg } },
    { Text = wezterm.nerdfonts.ple_right_half_circle_thick .. ' ' },
  }
end)

-- 右侧状态栏: Leader 提示 / 工作区 / 时间
config.status_update_interval = 1000
wezterm.on('update-status', function(window, _)
  local cells = {}
  local function add(color, text)
    table.insert(cells, { Foreground = { Color = color } })
    table.insert(cells, { Text = text })
  end

  if window:leader_is_active() then
    add(theme.red, wezterm.nerdfonts.md_keyboard .. ' LEADER  ')
  end
  add(theme.mauve, wezterm.nerdfonts.cod_server_environment .. ' ' .. window:active_workspace() .. '  ')
  add(theme.peach, wezterm.nerdfonts.md_clock_outline .. ' ' .. wezterm.strftime '%H:%M' .. '  ')

  window:set_right_status(wezterm.format(cells))
end)

-- ============================================================
-- 4. 默认 Shell 与启动菜单
-- ============================================================
-- 用 where.exe 解析 pwsh 的真实路径 (兼容 Store / MSI / winget / scoop 安装)
-- 注意: Store 版的 pwsh 是应用执行别名, 不能用 io.open 检测, 所以这里不做文件检测
local function find_pwsh()
  local ok, success, stdout = pcall(wezterm.run_child_process, { 'where.exe', 'pwsh.exe' })
  if ok and success and stdout then
    local first = stdout:match('[^\r\n]+')
    if first and #first > 0 then return first end
  end
  return nil
end

local shell = find_pwsh() or 'powershell.exe'

config.default_prog = { shell, '-NoLogo' }
config.default_cwd = wezterm.home_dir
config.launch_menu = {
  { label = 'PowerShell', args = { shell, '-NoLogo' } },
  { label = 'Windows PowerShell', args = { 'powershell.exe', '-NoLogo' } },
  { label = 'CMD', args = { 'cmd.exe' } },
  { label = 'Git Bash', args = { 'C:\\Program Files\\Git\\bin\\bash.exe', '-i', '-l' } },
}
-- WSL 发行版会自动出现在启动器 (Leader + l) 的 Domains 里

-- ============================================================
-- 5. 性能 / 行为
-- ============================================================
config.front_end = 'WebGpu'            -- 有渲染问题时改成 'OpenGL'
config.webgpu_power_preference = 'HighPerformance'
config.max_fps = 120
config.animation_fps = 60
config.scrollback_lines = 20000
config.enable_scroll_bar = false
config.check_for_updates = false
config.window_close_confirmation = 'AlwaysPrompt'
config.skip_close_confirmation_for_processes_named = {
  'pwsh.exe', 'powershell.exe', 'cmd.exe', 'bash.exe', 'wsl.exe',
}

-- ============================================================
-- 6. 快捷键
-- ============================================================
-- Leader = Alt+q (避开 PowerShell/readline 常用的 Ctrl 组合)
config.leader = { key = 'q', mods = 'ALT', timeout_milliseconds = 1200 }

local keys = {
  -- 复制 / 粘贴: 有选区则复制, 没有则发送 Ctrl+C
  {
    key = 'c', mods = 'CTRL',
    action = wezterm.action_callback(function(window, pane)
      local sel = window:get_selection_text_for_pane(pane)
      if sel and sel ~= '' then
        window:perform_action(act.CopyTo 'ClipboardAndPrimarySelection', pane)
        window:perform_action(act.ClearSelection, pane)
      else
        window:perform_action(act.SendKey { key = 'c', mods = 'CTRL' }, pane)
      end
    end),
  },
  { key = 'v', mods = 'CTRL', action = act.PasteFrom 'Clipboard' },

  -- 发送字面 Alt+q
  { key = 'q', mods = 'LEADER|ALT', action = act.SendKey { key = 'q', mods = 'ALT' } },

  -- 分屏
  { key = '|', mods = 'LEADER|SHIFT', action = act.SplitHorizontal { domain = 'CurrentPaneDomain' } },
  { key = '-', mods = 'LEADER', action = act.SplitVertical { domain = 'CurrentPaneDomain' } },
  { key = 'x', mods = 'LEADER', action = act.CloseCurrentPane { confirm = true } },
  { key = 'z', mods = 'LEADER', action = act.TogglePaneZoomState },

  -- 窗格间移动 (Alt + hjkl)
  { key = 'h', mods = 'ALT', action = act.ActivatePaneDirection 'Left' },
  { key = 'j', mods = 'ALT', action = act.ActivatePaneDirection 'Down' },
  { key = 'k', mods = 'ALT', action = act.ActivatePaneDirection 'Up' },
  { key = 'l', mods = 'ALT', action = act.ActivatePaneDirection 'Right' },

  -- 调整窗格大小 (进入 resize 模式, Esc 退出)
  { key = 'r', mods = 'LEADER', action = act.ActivateKeyTable { name = 'resize_pane', one_shot = false } },

  -- 标签页
  { key = 't', mods = 'LEADER', action = act.SpawnTab 'CurrentPaneDomain' },
  { key = 'n', mods = 'LEADER', action = act.ActivateTabRelative(1) },
  { key = 'p', mods = 'LEADER', action = act.ActivateTabRelative(-1) },
  {
    key = ',', mods = 'LEADER',
    action = act.PromptInputLine {
      description = wezterm.format { { Attribute = { Intensity = 'Bold' } }, { Text = '重命名标签页:' } },
      action = wezterm.action_callback(function(window, _, line)
        if line then window:active_tab():set_title(line) end
      end),
    },
  },

  -- 启动器 / 工作区 / 搜索
  { key = 'l', mods = 'LEADER', action = act.ShowLauncherArgs { flags = 'FUZZY|LAUNCH_MENU_ITEMS|DOMAINS' } },
  { key = 'w', mods = 'LEADER', action = act.ShowLauncherArgs { flags = 'FUZZY|WORKSPACES' } },
  { key = 'f', mods = 'LEADER', action = act.Search { CaseInSensitiveString = '' } },
  { key = '[', mods = 'LEADER', action = act.ActivateCopyMode },
  { key = 'Space', mods = 'LEADER', action = act.QuickSelect },

  -- 透明度开关
  {
    key = 'o', mods = 'LEADER',
    action = wezterm.action_callback(function(window, _)
      local o = window:get_config_overrides() or {}
      if o.window_background_opacity == 1.0 then
        o.window_background_opacity = 0.92
        o.win32_system_backdrop = 'Acrylic'
      else
        o.window_background_opacity = 1.0
        o.win32_system_backdrop = 'Disable'
      end
      window:set_config_overrides(o)
    end),
  },

  -- 最大化 / 还原切换 (Alt+Enter 是 WezTerm 自带的全屏切换)
  {
    key = 'm', mods = 'LEADER',
    action = wezterm.action_callback(function(window, _)
      if window:get_dimensions().is_full_screen then
        window:toggle_fullscreen()
      end
      window:maximize()
    end),
  },
  { key = 'M', mods = 'LEADER|SHIFT', action = wezterm.action_callback(function(window, _) window:restore() end) },

  -- 重新加载配置
  { key = 'R', mods = 'CTRL|SHIFT', action = act.ReloadConfiguration },
}

-- Alt+1..9 直接跳转到对应标签页
for i = 1, 9 do
  table.insert(keys, { key = tostring(i), mods = 'ALT', action = act.ActivateTab(i - 1) })
end
config.keys = keys

config.key_tables = {
  resize_pane = {
    { key = 'h', action = act.AdjustPaneSize { 'Left', 3 } },
    { key = 'j', action = act.AdjustPaneSize { 'Down', 3 } },
    { key = 'k', action = act.AdjustPaneSize { 'Up', 3 } },
    { key = 'l', action = act.AdjustPaneSize { 'Right', 3 } },
    { key = 'Escape', action = 'PopKeyTable' },
    { key = 'Enter', action = 'PopKeyTable' },
  },
}

-- 鼠标: 右键粘贴
config.mouse_bindings = {
  {
    event = { Down = { streak = 1, button = 'Right' } },
    mods = 'NONE',
    action = act.PasteFrom 'Clipboard',
  },
}

-- ============================================================
-- 7. 启动时最大化
-- ============================================================
-- 想用固定大小启动: 删掉下面这段, 窗口大小由 initial_cols / initial_rows 决定
wezterm.on('gui-startup', function(cmd)
  local _, _, window = wezterm.mux.spawn_window(cmd or {})
  window:gui_window():maximize()
end)

return config
```
