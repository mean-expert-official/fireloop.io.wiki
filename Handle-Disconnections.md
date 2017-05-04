![FireLoop.io](https://storage.googleapis.com/mean-expert-images/fireloop-logo.png)

## Handle Disconnections

Sometimes when a user is disconnected from the server, some business rules required to be applied. For example if your program is a chat application, you might want to show to others when a user disconnects.

`NOTE: Functionality available on loopback-component-realtime@1.0.0-rc.6 or above`

````js
import { BootScript } from '@mean-expert/boot-script';

interface Account {
    connected: boolean;
    save: Function;
}

@BootScript()
class OnDisconnect {

    constructor(protected app: any) {
        app.on('socket-disconnect', (socket: any) => this.handler);
    }

    handler(socket: { token: { userId: string } }): void {
        this.app.models.Account.findById(socket.token.userId, (err: Error, account: Account) => {
            account.connected = false;
            account.save();
        })
    }
}

module.exports = OnDisconnect;
````