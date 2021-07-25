In this example, we use [junegunn/vim-plug](https://github.com/junegunn/vim-plug) to install the required plugins.

Also we use [Shougo/deoplete.nvim](https://github.com/Shougo/deoplete.nvim) as a completion plugin.

## Neovim example (for Neovim 0.5+)

```lua
TODO
```

## LanguageClient-neovim example (for Vim 8.x or Neovim <0.5)

```vim
" install dependencies
function! s:installDependencies()
  call plug#begin('~/.vim/plugged')
  " LC-neovim
  Plug 'autozimu/LanguageClient-neovim', {
      \ 'branch': 'next',
      \ 'do': 'bash install.sh',
    " \ 'do':  'powershell -ExecutionPolicy Unrestricted .\install.ps1' " for Windows
      \ }
  Plug 'cohama/lexima.vim'

  " deoplete
  if has('nvim')
    Plug 'Shougo/deoplete.nvim', { 'do': ':UpdateRemotePlugins' }
  else
    Plug 'Shougo/deoplete.nvim'
    Plug 'roxma/nvim-yarp'
    Plug 'roxma/vim-hug-neovim-rpc'
  endif

  " ionide-vim
  Plug 'ionide/Ionide-vim', {
      \ 'do':  'make fsautocomplete',
    " \ 'do':  'powershell -ExecutionPolicy Unrestricted .\install.ps1' " for Windows
      \}

  call plug#end()
endfunction
call s:installDependencies()

" configure deoplete
let g:deoplete#enable_at_startup = 1
call deoplete#custom#option({
  \ 'auto_complete_delay': 100,
  \ })

" configure Ionide-vim
function! s:configureIonide()
  " https://github.com/ionide/Ionide-vim#show-tooltips-on-cursorhold
  if has('nvim') && exists('*nvim_open_win')
    set updatetime=1000
    augroup FSharpShowTooltip
      autocmd!
      autocmd CursorHold *.fs,*.fsi,*.fsx call fsharp#showTooltip()
    augroup END
  endif

  let g:fsharp#exclude_project_directories = ['paket-files']
endfunction
call s:configureIonide()

" set bindings for LSP features
function s:setLSPBindings()
  nnoremap <silent> xd :call LanguageClient#textDocument_definition()<CR>
  nnoremap <silent> xn :call LanguageClient#textDocument_rename()<CR>
  nnoremap <silent> xf :call LanguageClient#textDocument_formatting()<CR>
  nnoremap <silent> xt :call LanguageClient#textDocument_typeDefinition()<CR>
  nnoremap <silent> xr :call LanguageClient#textDocument_references()<CR>
  nnoremap <silent> xh :call LanguageClient#textDocument_hover()<CR>
  nnoremap <silent> xs :call LanguageClient#textDocument_documentSymbol()<CR>
  nnoremap <silent> xa :call LanguageClient#textDocument_codeAction()<CR>
  nnoremap <silent> xx :call LanguageClient_contextMenu()<CR>
endfunction()
call s:setLSPBindings()
```