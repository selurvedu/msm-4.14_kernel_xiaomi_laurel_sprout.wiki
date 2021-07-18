# Home

## About this repo

This repository contains the Linux kernel source code for Xiaomi Mi A3.

This repository is available on [GitLab.com](https://gitlab.com/selurvedu/msm-4.14_kernel_xiaomi_laurel_sprout) and [GitHub](https://github.com/selurvedu/msm-4.14_kernel_xiaomi_laurel_sprout). Besides cloning from scratch, you can add it as a new remote to an existing clone of an upstream repo, or any other repo descending from it.

## Upstream repos

Name|URI|Description
----|---|-----------
msm-4.14|<https://source.codeaurora.org/quic/la/kernel/msm-4.14>|Linux kernel release 4.14 source code for Qualcomm MSM devices, hosted by Code Aurora Forum
MiCode|<https://github.com/MiCode/Xiaomi_Kernel_OpenSource>|Linux kernel source code for Xiaomi devices

## Branches

Name|Android version|Base branch|Base tag|Description
----|---------------|-----------|--------|-----------
||Android Pie|||Xiaomi did not publish the kernel source code for Android Pie, despite pre-installing it on the devices they were selling
[laurel-q-oss](../commits/laurel-q-oss)|Android Q|[MiCode/laurel-q-oss](https://github.com/MiCode/Xiaomi_Kernel_OpenSource/commits/laurel-q-oss) (unmodified)|[LA.UM.8.11.r1-01200-NICOBAR.0](../releases/tag/LA.UM.8.11.r1-01200-NICOBAR.0) from msm-4.14; Linux 4.14.117|
[laurel-r-oss](../commits/laurel-r-oss)|Android R|[MiCode/laurel-r-oss](https://github.com/MiCode/Xiaomi_Kernel_OpenSource/commits/laurel-r-oss) (unmodified)|[LA.UM.9.11.r1-02100-NICOBAR.0](../releases/tag/LA.UM.9.11.r1-02100-NICOBAR.0) from msm-4.14; Linux 4.14.180|The code itself is based on the mentioned tag, but the patch from Xiaomi was committed on top of a much older commit, [9f5020f](https://github.com/MiCode/Xiaomi_Kernel_OpenSource/commit/9f5020f76a12bd8dcf9bd8b0dc00aeb9cc3d71bd). As a result, the patch is really huge and suboptimal, containing lots of changes that Xiaomi did not make ([more info here](https://github.com/MiCode/Xiaomi_Kernel_OpenSource/issues/2161#issuecomment-882030712))
[laurel-r-oss_rebased](../commits/laurel-r-oss_rebased)|Android R|laurel-r-oss|Same as above|The aforementioned branch from Xiaomi, rebased onto the actual tag, effectively shrinking the patch
[laurel-r-oss_cleaned](../commits/laurel-r-oss_cleaned)|Android R|laurel-r-oss_rebased|Same as above|Same as above, but with the pointless copyright line additions removed, making an even more concise patch
