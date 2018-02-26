package com.example.yangwenhan.project;

import io.searchbox.annotations.JestId;

/**
 * Created by yangwenhan on 2018/2/25.
 */

public class Bid {

    @JestId
    private String userName;
    private float amount;

    public Bid(){}

    public Bid(String userName, float amount){
        this.userName = userName;
        this.amount = amount;
    }

    public String getUserName() {
        return userName;
    }

    public float getAmount() {
        return amount;
    }

    public void setUserName(String userName) {
        this.userName = userName;
    }

    public void setAmount(float amount) {
        this.amount = amount;
    }

    public String toString(){
        return "Name: " + userName + " " + "Amount: " + amount;
    }
}
