Stage Manager's taxonomy of terms is based off theatre and acting.

1. **Theatre**: The client tool used to run PlayBooks
1. **PlayBook(s)**: A collection of Acts that is associated with a particular element of a computer or device that needs to be under configuration management
1. **Act(s)**: The individual files that contain **Method(s)** that perform a particular change to a system
1. **Method(s)**: The smallest unit of change based off some object or task on a computer. For example the *File Method* is used to manage the content, availability, permissions, ownerships, etc. of a file.
1. **Epic(s)**: A collection of **PlayBooks** that define the configuration state of a device. These are normally assigned based off various bits of information such as type of device, hostname, etc.
1. **Director**: The service that determines which **Epics** a system should be assigned to based off facts sent to it from the `theatre` client, such as type of device, hostname, etc.
1. **Wardrobe**: The service that houses and makes available the PlayBooks and any artifacts that need to be used by the PlayBooks during a **Performance**
1. **Performance**: The cycle of running the **PlayBooks** by the `theatre` client to affect change on a system
1. **Critic**: The service that **Performance** success or failures are reported on by the `theatre` client