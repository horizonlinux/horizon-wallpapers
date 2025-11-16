# Maintainer: Marcel Mrówka (Microwave) <micro.mail88@gmail.com>

pkgname=horizon-wallpapers
pkgver=2025.11
pkgrel=1
pkgdesc='Default Horizon wallpapers.'
arch=('any')

source=(
  'ZlataPraha/metadata.json'
  'ZlataPraha/contents/screenshot.jpg'
  'ZlataPraha/contents/images/5755x3369.jpg'
  'WarsawBlueHour/metadata.json'
  'WarsawBlueHour/contents/screenshot.jpg'
  'WarsawBlueHour/contents/images/4725x2658.jpg'
)

package() {
  local group link mode source_file user
  declare -A directories
  declare -A files


  # associative array with directories and their assigned mode, user and group
  # all paths are relative to the root directory /
  directories=(
    ["usr/share/wallpapers"]="755:0:0"
  )

  files=(
    ["usr/share/wallpapers/ZlataPraha/metadata.json"]="ZlataPraha/metadata.json:644:0:0"
	["usr/share/wallpapers/ZlataPraha/contents/screenshot.jpg"]="lataPraha/contents/screenshot.jpg:644:0:0"
	["usr/share/wallpapers/ZlataPraha/contents/images/5755x3369.jpg"]="ZlataPraha/contents/images/5755x3369.jpg:644:0:0"
	["usr/share/wallpapers/WarsawBlueHour/metadata.json"]="WarsawBlueHour/metadata.json:644:0:0"
	["usr/share/wallpapers/WarsawBlueHour/contents/screenshot.jpg"]="WarsawBlueHour/contents/screenshot.jpg:644:0:0"
	["usr/share/wallpapers/WarsawBlueHour/contents/images/4725x2658.jpg"]="WarsawBlueHour/contents/images/4725x2658.jpg:644:0:0"
  )

  cd "$pkgdir"

  for dir in "${!directories[@]}"; do
    mode="$(cut -f 1 -d ':' <<< "${directories[$dir]}")"
    user="$(cut -f 2 -d ':' <<< "${directories[$dir]}")"
    group="$(cut -f 3 -d ':' <<< "${directories[$dir]}")"

    install -vdm "$mode" -o "$user" -g "$group" "$dir"
  done

  for link in "${!symlinks[@]}"; do
    ln -sv "${symlinks[$link]}" "$link"
  done

  for target_file in "${!files[@]}"; do
    source_file="$(cut -f 1 -d ':' <<< "${files[$target_file]}")"
    mode="$(cut -f 2 -d ':' <<< "${files[$target_file]}")"
    user="$(cut -f 3 -d ':' <<< "${files[$target_file]}")"
    group="$(cut -f 4 -d ':' <<< "${files[$target_file]}")"

    install -vDm "$mode" -o "$user" -g "$group" "$srcdir/$source_file" "$target_file"
  done
}
