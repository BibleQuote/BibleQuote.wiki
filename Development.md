# Development

1. Install [Embarcadero RAD Studio 10.3 Rio](https://www.embarcadero.com/products/rad-studio)
2. Install additional components
    - VirtualTreeview `Components\VirtualTreeview\Packages\RAD Studio 10.2\VirtualTreesD.dproj`
    - HtmlView `Components\HtmlView\FrameViewer2006.dproj`
    - CoolTrayIcon `Components\TrayIcon\Delphi\CoolTrayIcon_XE10.dproj`
    - TChromeTabs
        - Compile `Components\TChromeTabs\Packages\Delphi DX10.3\ChromeTabs_R.dpk`
        - Compile and Install `Components\TChromeTabs\Packages\Delphi DX10.3\ChromeTabs_D.dpk`
    - BqComponents `Components\BqComponents\BqComponents.dproj`
3. Build project
4. Run BibleQuote.exe from `Output` directory.