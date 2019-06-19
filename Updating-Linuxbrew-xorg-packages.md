_<p align="right">This (quick) guide is for current and future <u>maintainers</u> of Linuxbrew/xorg.</p>_

1. Get homebrew-livecheck that works with Linuxbrew/xorg:
     
      ```bash
      brew tap homebrew/livecheck
      cd $(brew --repo homebrew/livecheck)
      git fetch https://github.com/maxim-belkin/homebrew-livecheck.git livecheck-xorg:livecheck-xorg
      git checkout livecheck-xorg
      ```
1. Find formulae that have to be updated:

      ```bash
      cd $(brew --repo linuxbrew/xorg)/Formula
      echo -n "" > ../TODO.txt
      for file in *.rb
      do 
        echo Processing $file
        brew livecheck -n ${file%.rb} 2>/dev/null 1>>../TODO.txt
      done
      ```
1. Create a new "Update packages" [issue](https://github.com/Linuxbrew/homebrew-xorg/issues/new) in this repository documenting the packages that have to be updated. You may use the following code snippet to generate a list with check-boxes:
      ```bash
      sed 's|^| - [ ] |; s| (guessed) :||;' ../TODO.txt > ../TODO.issue.txt
      ```
1. Figure out the order in which to update the packages: start with those that have fewer dependencies on packages in Linuxbrew/xorg:
      ```bash
      for file in $(cut -d' ' -f1 ../TODO.txt);
      do
        grep -Hc "depends_on.*linuxbrew/xorg/" $file.rb
      done | sed 's|:| |' | sort -nk2 > ../TODO.order.txt
     ```
1. Proceed with updating formulae!