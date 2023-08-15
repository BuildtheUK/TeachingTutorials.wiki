Tutorial Events provide an API for accessing features of the Tutorials plugin from other plugins.

The Tutorials database has an `Events` table which is read on a recurring basis. Externals plugins can insert events such as 'Start Next Tutorial', 'Redo Compulsory Tutorial' and 'Open Admin Menu' and the tutorials plugin will pick these up and perform the actions as if they were done from the Tutorial's own GUI.

This allows you to integrate Tutorials into your own GUIs and server systems.