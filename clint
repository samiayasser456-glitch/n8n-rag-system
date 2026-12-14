#include "socket_client.h"
#include "common.h"
#include <cstring>
#include <unistd.h>
#include <arpa/inet.h>
#include <thread>
#include <string>

int sock = -1;
bool running = false;
std::string current_name;
int msg_counter = 1;

void receive_msg() {
    ChatMessage msg;
    while (running) {
        if (recv(sock, &msg, sizeof(msg), 0) <= 0) {
            running = false;
            break;
        }
        deliverIncoming(msg);
    }
}

bool startSocketChat(const std::string& ip, const std::string& name) {
    current_name = name;
    sock = socket(AF_INET, SOCK_STREAM, 0);
    if (sock < 0) return false;

    sockaddr_in addr{};
    addr.sin_family = AF_INET;
    addr.sin_port = htons(SERVER_PORT);
    if (inet_pton(AF_INET, ip.c_str(), &addr.sin_addr) <= 0) {
        close(sock);
        sock = -1;
        return false;
    }

    if (connect(sock, (sockaddr*)&addr, sizeof(addr)) < 0) {
        close(sock);
        sock = -1;
        return false;
    }

    running = true;
    std::thread(receive_msg).detach();
    return true;
}

bool sendSocketMsg(const std::string& text) {
    if (!running || sock < 0) return false;

    ChatMessage msg{};
    strncpy(msg.sender, current_name.c_str(), MAX_NAME_LEN - 1);
    strncpy(msg.content, text.c_str(), MAX_MSG_LEN - 1);
    msg.msg_id = msg_counter++;

    return send(sock, &msg, sizeof(msg), 0) > 0;
}

void stopSocketChat() {
    running = false;
    if (sock >= 0) {
        shutdown(sock, SHUT_RDWR);
        close(sock);
        sock = -1;
    }
}
