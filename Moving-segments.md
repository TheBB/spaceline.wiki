I use split window a lot so I moved some of the segments further to the left so I can always see them.
I also have a lot of minor modes so they can take up a lot of space on the mode-line 
Here I move buffer-position, hud, point-position and line-colum to the center of the mode-line.

    (defun spaceline-custom-theme (&rest additional-segments)
      "Install the mode-line used by Spacemacs with my custom segment placement.

    ADDITIONAL-SEGMENTS are inserted on the right, between `global' and
    `buffer-position'."
      (interactive)
      (apply 'spaceline--custom-theme
         '((persp-name
            workspace-number
            window-number)
           :fallback evil-state
           :separator "|"
           :face highlight-face)
         '(buffer-modified   ;; asterisk showings modified buffer
           buffer-size
           buffer-id         ;; buffer name
           remote-host
           )
         additional-segments))

    (defun spaceline--custom-theme (left second-left &rest additional-segments)
      "Convenience function for the spacemacs and Emacs themes.
    LEFT SECOND-LEFT>>  <<ADDITIONAL-SEGMENTS are added in that order."
      (spaceline-install `(,left
                anzu
                auto-compile
                ,second-left
                ((buffer-position
                  hud
                  point-position
                  line-column)
                 :separator " | ")
                major-mode
                (process :when active)
                ((flycheck-error flycheck-warning flycheck-info)
                 :when active)
                (minor-modes :when active)
                (mu4e-alert-segment :when active)
                (erc-track :when active)
                (version-control :when active)
                (org-pomodoro :when active)
                (org-clock :when active)
                nyan-cat)

              `(which-function
                (python-pyvenv :fallback python-pyenv)
                purpose
                (battery :when active)
                selection-info
                input-method
                buffer-encoding-abbrev
                (global :when active)
                ,@additional-segments
                ))
      (setq-default mode-line-format '("%e" (:eval (spaceline-ml-main)))))
